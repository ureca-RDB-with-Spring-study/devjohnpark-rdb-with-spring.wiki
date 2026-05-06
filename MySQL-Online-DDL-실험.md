
> 서비스 운영 중 무중단 테이블 변경(Online DDL) 시 MDL(Metadata Lock) 병목을 실제 부하 환경에서 관찰한 실험 orders 5,000,000건 기준

---

## 1. 실험 환경 스펙

### 인프라 구성

| 구성요소        | 사양                                       | 역할                    |
| ----------- | ---------------------------------------- | --------------------- |
| App EC2     | t3.small (2 vCPU, 2GB RAM)               | Spring Boot 앱 컨테이너 실행 |
| k6 EC2      | t3.small (2 vCPU, 2GB RAM)               | 부하 발생기                |
| RDS MySQL   | db.t4g.micro (2 vCPU, 1GB RAM), gp3 20GB | 운영 데이터베이스             |
| MySQL 버전    | 8.4.8                                    | -                     |
| Spring Boot | 3.x, JDK 21                              | -                     |
| HikariCP    | maximum-pool-size: 5, minimum-idle: 2    | 커넥션 풀                 |

### 커넥션 풀 크기 설정

일반적으로 많이 쓰이는 공식은 HikariCP 권장 공식 `pool size = (CPU 코어 수 × 2) + 유효 디스크 수`이며, 디스크 I/O가 대부분인 DB 작업에서는 단순하게 `pool size = CPU 코어 수 × 2`으로 잡았다. db.t4g.micro은 2 vCPU이므로 커넥션 풀크기를 2 ~ 5로 잡았다. 커넥션 풀 크기를 과도하게 늘릴경우에는 대기하는 스레드가 많아지고 I/O 완료시 CPU 경쟁이 붙고 스레드간에 컨텍스트 스위칭도 늘어남으로 오버헤드가 늘어난다. 물론 점직전으로 증가시켜서 테스트해봐야하지만 보수적으로 5까지로 잡았다.


### 데이터 규모

| 테이블       | 건수                                 |
| --------- | ---------------------------------- |
| customers | 10,000건                            |
| products  | 1,000건                             |
| orders    | **5,000,000건**                     |


---

## 2. 통신 플로우

### 실험 스크립트 실행 구조

```
로컬 Mac
└── scripts/experiment/multi-alter.sh (오케스트레이터)
    │
    ├── [1] AWS CLI로 인프라 정보 수집
    │       App EC2 Instance ID / Private IP
    │       K6  EC2 Instance ID
    │       RDS Endpoint (terraform output)
    │       DB Password (infra/terraform.tfvars)
    │
    ├── [2] SSM 포트포워딩 (RDS 접근)
    │       로컬 localhost:3307
    │           ↓ AWS SSM 터널
    │       App EC2 (SSM Agent, IAM Role 보유)
    │           ↓ VPC 내부 (RDS SG: App EC2만 허용)
    │       RDS MySQL :3306
    │
    ├── [3] SSM send-command (k6 시작)
    │       로컬 → SSM → K6 EC2
    │       - script-experiment.js를 base64로 인코딩
    │       - SSM send-command로 K6 EC2에 전송 및 디코딩
    │       - nohup k6 run ... &  (백그라운드 실행)
    │
    ├── [4] 모니터 루프 (로컬에서 RDS 폴링, 1초 간격)
    │       mysql -h 127.0.0.1 -P 3307 ...
    │       ├── information_schema.INNODB_TRX        → active_trx
    │       ├── performance_schema.data_lock_waits   → lock_waits
    │       ├── performance_schema.metadata_locks    → mdl_pending
    │       ├── information_schema.PROCESSLIST       → waiting, processes
    │       └── → results/*.csv 저장
    │
    ├── [5] ALTER TABLE 실행 (로컬 → SSM 터널 → RDS)
    │       mysql -h 127.0.0.1 -P 3307 -e "ALTER TABLE ..."
    │
    └── [6] 정리 (완료 시)
            SSM send-command → K6 EC2: pkill k6
            SSM send-command → K6 EC2: cat /tmp/k6-experiment.log
            결과 로컬 저장
```

### k6 트래픽 경로

```
K6 EC2 (k6 run)
    ↓ VPC 내부 (Private IP 10.0.0.243)
App EC2 :80 (Docker → Spring Boot)
    ↓ HikariCP pool=5
RDS MySQL :3306
```

> k6 EC2와 App EC2는 동일 VPC 내부에 위치하므로 Private IP로 통신 (인터넷 게이트웨이 미경유, 비용 절감)

---

## 3. 부하 테스트 설정

**파일:** `loadtest/script-experiment.js`

```javascript
executor: 'constant-arrival-rate'
rate: 200          // 초당 200 요청 (고정)
timeUnit: '1s'
duration: '15m'
preAllocatedVUs: 100
maxVUs: 500
```

**실제 결과:**
- 목표 200 req/s → **200 req/s 정확히 달성**
- 실사용 VU: **1~3개** (응답이 빠르므로 VU 재사용 효율 높음)
- API: `POST /api/orders` (customerId: 1~10000 랜덤, productId: 1~1000 랜덤)

---

## 4. 시나리오 및 결과

### 모니터링 지표 설명

| 컬럼               | 출처                        | 의미                     |
| ---------------- | ------------------------- | ---------------------- |
| active_trx       | INNODB_TRX                | 현재 진행 중인 InnoDB 트랜잭션 수 |
| lock_waits       | data_lock_waits           | InnoDB 행 레벨 락 대기 수     |
| mdl_pending      | metadata_locks            | MDL 대기 중인 세션 수         |
| waiting_sessions | PROCESSLIST (STATE != '') | 실행 대기 중인 세션 수          |
| total_processes  | PROCESSLIST               | 전체 MySQL 커넥션 수         |
| max_wait_secs    | INNODB_TRX                | 가장 오래된 트랜잭션 대기 시간      |

* Metadata Lock (MDL)
	- 테이블 구조 를 보호
	- DDL(ALTER, DROP)과 DML(SELECT, INSERT, UPDATE) 간 충돌 방지
	- 트랜잭션이 테이블에 접근하는 순간 자동 획득, 트랜잭션 종료 시 해제


* Row Lock (행 레벨 락)
	- 특정 행의 데이터 를 보호
	- DML끼리 같은 행을 동시에 수정하려 할 때 충돌
	- InnoDB의 인덱스 레코드에 걸림

### 시나리오 01: ADD COLUMN NOT NULL (DEFAULT 없음)

```sql
ALTER TABLE orders ADD COLUMN payment_method VARCHAR(50) NOT NULL;
```

| Phase        | active_trx | mdl_pending | waiting | processes | ALTER 소요 |
| ------------ | ---------- | ----------- | ------- | --------- | -------- |
| before (60s) | 1~2        | 0           | 2~4     | 9         | -        |
| during       | **미포착**    | -           | -       | -         | **1초**   |
| after (20s)  | 0~2        | 0           | 2~3     | 9         | -        |

#### 결과 해석

- 5M건에서도 1초 완료 → MySQL 8.4가 COPY 대신 **INSTANT으로 자동 선택**
- MySQL 8.0.29+에서 `NOT NULL` 컬럼도 조건에 따라 INSTANT 처리 가능
- 트래픽 영향 없음


### 시나리오 02: ADD COLUMN NULL DEFAULT 'UNKNOWN'

```sql
ALTER TABLE orders ADD COLUMN payment_method VARCHAR(50) NULL DEFAULT 'UNKNOWN';
```


| Phase        | active_trx | mdl_pending | waiting | processes | ALTER 소요 |
| ------------ | ---------- | ----------- | ------- | --------- | -------- |
| before (60s) | 1          | 0           | 2~3     | 9         | -        |
| during       | **미포착**    | -           | -       | -         | **1초**   |
| after (20s)  | 1~3        | 0           | 2~3     | 9         | -        |

#### 결과 해석

- INSTANT 알고리즘 → 메타데이터만 변경 (수 ms)
- 5M건에서도 물리적 테이블 변경 없음
- 트래픽에 영향 없음, processes 변화 없음


### 시나리오 03: MODIFY COLUMN order_id INT → BIGINT 

```sql
ALTER TABLE orders MODIFY COLUMN order_id BIGINT AUTO_INCREMENT;
```


| Phase        | active_trx | mdl_pending | waiting | processes | ALTER 소요 |
| ------------ | ---------- | ----------- | ------- | --------- | -------- |
| before (60s) | 1~2        | 0           | 2~4     | 9         | -        |
| **during**   | **6**      | **0**       | **8**   | **10**    | **94초**  |
| after 직후     | 3          | 0           | **7**   | 9         | -        |
| after (안정)   | 1~2        | 0           | 2~3     | 9         | -        |

#### during 구간 타임라인

```
02:27:30  ALTER 시작
          processes: 9 → 10  (ALTER 전용 세션 +1)
          active_trx: 1 → 6  (INSERT 트랜잭션이 MDL로 commit 대기)
          waiting:    2 → 8  (HikariCP 커넥션 대부분 MDL 대기)
          ...94초간 동일 상태 유지 (41개 샘플 포착)...
02:29:03  ALTER 완료
02:29:04  waiting: 7 (스파이크) → 대기 중이던 INSERT 일시 처리
02:29:07  waiting: 2 (정상 복귀)
```

#### 결과 해석

- `processes=10` (+1): ALTER TABLE 전용 커넥션 추가
- `active_trx=6`: k6 INSERT 트랜잭션이 MDL 해제를 기다리며 누적
- `waiting=8`: HikariCP pool=5 중 대부분이 MDL 대기 상태 → 사실상 pool 전체 점유
- `after waiting=7 스파이크`: ALTER 완료로 MDL 해제 → 94초간 쌓인 요청 한꺼번에 처리 (thundering herd)
- **pool=5 기준 connection-timeout(30s)이 도래하면 SQLTimeoutException → HTTP 500 발생**


### 시나리오 04: DROP COLUMN payment_method

```sql
ALTER TABLE orders DROP COLUMN payment_method;
```

| Phase | active_trx | mdl_pending | waiting | processes | ALTER 소요 |
|-------|-----------|------------|---------|-----------|-----------|
| before (60s) | 1~2 | 0 | 2~4 | 9 | - |
| during | **미포착** | - | - | - | **1초** |
| after (20s) | 0~2 | 0 | 2~4 | 9 | - |

#### 결과 해석

- DROP COLUMN은 INSTANT 알고리즘 → 5M건에서도 1초 완료
- 트래픽 영향 없음

---

## 5. 종합 분석

### 시나리오별 요약

| 시나리오                  | 실제 알고리즘      | 소요시간    | during active_trx | during waiting | 트래픽 영향 |
| --------------------- | ------------ | ------- | ----------------- | -------------- | ------ |
| ADD NOT NULL          | INSTANT (자동) | 1초      | 미포착               | 미포착            | **없음** |
| ADD NULL DEFAULT      | INSTANT      | 1초      | 미포착               | 미포착            | **없음** |
| **MODIFY INT→BIGINT** | **COPY**     | **94초** | **6**             | **8**          | **심각** |
| DROP COLUMN           | INSTANT      | 1초      | 미포착               | 미포착            | **없음** |

### 데이터 규모별 COPY 알고리즘 소요시간 비교

| 데이터 규모 | 환경 | ALTER 소요 | during 샘플 수 |
|-----------|------|-----------|--------------|
| 159,500건 | 로컬 Docker | 1초 | 1개 |
| 159,500건 | RDS gp3 | 3초 | 1개 |
| **5,159,729건** | **RDS gp3** | **94초** | **41개** |

### processes 해석

```
평시 total_processes = 9
├── HikariCP pool: 5개 (Sleep 상태, 유휴 대기)
├── 모니터 스크립트 CLI: ~4개 (각 쿼리마다 새 연결)
└── 앱 처리 중인 연결: pool에서 재사용

ALTER 실행 시 total_processes = 10
└── ALTER TABLE 전용 세션 +1
```

### COPY 알고리즘 중 커넥션 풀 상태

```
k6 200 req/s → App EC2 → HikariCP pool=5 → RDS

ALTER TABLE COPY 94초 실행 구간:
  ├── 커넥션 1: INSERT commit 대기 (MDL 대기)
  ├── 커넥션 2: INSERT commit 대기 (MDL 대기)
  ├── 커넥션 3: INSERT commit 대기 (MDL 대기)
  ├── 커넥션 4: INSERT commit 대기 (MDL 대기)
  └── 커넥션 5: INSERT commit 대기 (MDL 대기)

  → pool=5 전체 점유
  → 신규 요청은 connection-timeout(30초) 대기
  → 30초 초과 시 SQLTimeoutException → HTTP 500
```

### MDL 관찰이 어려운 이유

```
MDL 흐름:
  ALTER TABLE 시작
      → Exclusive MDL 획득 시도
      → 진행 중인 트랜잭션 완료 대기 (수 ms)
      → Exclusive MDL 획득
      → COPY 작업 (94초)
      → MDL 해제
      → 대기 중인 DML 재개

문제:
  - Spring Boot 트랜잭션: INSERT 1건 = 수 ms 완료
  - MDL 대기 구간: 수십 ms 이내
  - 폴링 간격: 1초
  → mdl_pending이 순간 발생했다가 폴링 전에 해소
  → 간접 지표(active_trx, waiting 급등)로만 확인 가능
```

#### MDL 관측을 위한 실험 조정

1. **폴링 간격 1초** → MDL 대기 수십 ms 구간 직접 포착 불가
2. **mdl_pending 항상 0** → 간접 지표(active_trx, waiting)로만 MDL 효과 확인
3. **connection-timeout 미도달** → 94초 COPY 중 HTTP 500 미발생 (pool 대기 중 완료)

```bash
# 1. 폴링 간격 단축으로 MDL 직접 관찰
INTERVAL=0.1  # 100ms

# 2. 장시간 트랜잭션으로 MDL 강제 유발
mysql -e "BEGIN;
  SELECT * FROM orders LIMIT 1 FOR UPDATE;
  SELECT SLEEP(60);
COMMIT;" &
# 위 상태에서 ALTER TABLE 실행 → mdl_pending 확실히 관찰 가능

# 3. connection-timeout 단축으로 HTTP 500 재현
# application-prod.yml: connection-timeout: 5000 (5초)
# → COPY 94초 중 pool 고갈 시 SQLTimeoutException 발생 확인
```

### `lock_waits`가 0인 이유

실험 워크로드가 `POST /api/orders`, 즉 `INSERT` 단일 오퍼레이션이었기 때문에 `lock_waits`는 0이었다.

이유는 크게 두 가지다.

#### 1. `INSERT`는 행 레벨 충돌이 없다

`data_lock_waits`는 서로 다른 트랜잭션이 같은 행을 두고 경쟁할 때 발생한다.

예를 들면 다음과 같은 상황이다.

```sql
UPDATE products
SET stock_quantity = stock_quantity - 1
WHERE product_id = 1;
```

여러 트랜잭션이 동시에 같은 `product_id = 1` 행을 수정하면 행 레벨 락 충돌이 발생할 수 있다.

하지만 이번 실험의 요청은 주문 생성이었다.

```sql
INSERT INTO orders (...)
VALUES (...);
```

각 `INSERT`는 새로운 행을 생성한다. 따라서 기존 행을 두고 다른 트랜잭션과 경쟁하지 않는다.

결과적으로 InnoDB 행 레벨 락 충돌은 발생하지 않았다.

#### 2. `ALTER` 중 대기는 MDL 대기다

`ALTER TABLE ... ALGORITHM=COPY` 실행 중에는 테이블 구조 변경을 위해 Metadata Lock, 즉 MDL이 사용된다.

흐름은 다음과 같다.

```text
ALTER TABLE COPY 실행
  → Exclusive MDL 보유
  → 새 INSERT 트랜잭션들이 MDL 해제 대기
  → waiting_sessions = 8
  → data_lock_waits = 0
```

즉, 대기는 발생했다.  
하지만 그 대기는 **행 레벨 락 대기**가 아니라 **Metadata Lock 대기**였다.

따라서 `waiting_sessions`는 증가했지만, `data_lock_waits` 기반의 `lock_waits`는 0으로 나타났다.

| 지표 | 출처 | 의미 |
|---|---|---|
| `waiting_sessions` | `PROCESSLIST` | MDL 대기를 포함한 모든 대기 상태 |
| `lock_waits` | `data_lock_waits` | InnoDB 행 레벨 락 충돌만 |

---

## 정리

이번 실험에서는 `ALTER TABLE COPY` 때문에 요청들이 대기했다.  
하지만 대기 원인은 행 레벨 락이 아니라 Metadata Lock이었다.

그래서 결과는 다음과 같이 해석해야 한다.

```text
waiting_sessions 증가 = MDL 대기 발생
lock_waits = 0       = 행 레벨 락 충돌 없음
```

`lock_waits`를 발생시키려면 여러 트랜잭션이 동일 row를 `UPDATE` 또는 `DELETE`하는 시나리오가 필요하다.

예를 들어 재고 차감 경쟁 시나리오가 적합하다.

```sql
UPDATE products
SET stock_quantity = stock_quantity - 1
WHERE product_id = 1;
```


### Online DDL 안전 가이드

| 작업                        | 알고리즘            | 소요(5M건) | 운영 중 안전 여부 | 권장 방법                                |
| ------------------------- | --------------- | ------- | ---------- | ------------------------------------ |
| ADD COLUMN NULL DEFAULT   | INSTANT         | 1초      | **안전**     | 직접 실행 가능, 가급적 트래픽 낮은 시간대             |
| DROP COLUMN               | INSTANT         | 1초      | **안전**     | 직접 실행 가능, 가급적 트래픽 낮은 시간대             |
| ADD INDEX                 | INPLACE         | 수십 초    | 주의         | 트래픽 낮은 시간대                           |
| MODIFY 타입 변경              | **COPY**        | **94초** | **위험**     | pt-online-schema-change 또는 gh-ost 권장 |
| ADD NOT NULL (DEFAULT 없음) | INSTANT (자동 선택) | 1초      | 안전         | 직접 실행 가능, 가급적 트래픽 낮은 시간대             |

---
