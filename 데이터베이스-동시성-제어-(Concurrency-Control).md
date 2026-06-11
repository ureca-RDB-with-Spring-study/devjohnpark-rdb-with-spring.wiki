## 3가지 동시성 문제

1. **Dirty Read**: 한 트랜잭션이 아직 `COMMIT` 하지 않은, 수정 중인 데이터를 다른 트랜잭션이 읽는 것
2. **Non-Repeatable Read**:  한 트랜잭션 내에서 똑같은 `SELECT` 쿼리를 두 번 실행했는데, 그 사이에 다른 트랜잭션이 값을 수정하고 `COMMIT` 하여 두 쿼리의 결과가 다르게 나오는 현상
3. **Phantom Read**: 한 트랜잭션 내에서 특정 범위의 데이터를 두 번 읽었는데, 중간에 다른 트랜잭션이 새로운 행을 `INSERT` 하고 `COMMIT` 하여, 첫 번째 조회에서는 없었던 새로운 행(유령)이 두 번째 조회에서 나타나는 현상

### 1. Dirty Read

T2가 T1의 미커밋 값(40000)을 읽고, 이후 T1이 롤백해 그 값이 무효가 된다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1
    participant DB as DB Server
    participant T2 as 트랜잭션 2
    Note over DB: 초기 A = 50000
    T1->>DB: BEGIN
    T1->>DB: UPDATE A = 40000 (미커밋)
    T2->>DB: BEGIN
    T2->>DB: SELECT A
    DB-->>T2: 40000 (미커밋 값을 읽음)
    Note over T2: ❌ 커밋 안 된 값을 신뢰
    T1->>DB: ROLLBACK
    Note over DB: A = 50000 (40000은 무효)
    Note over T2: 존재한 적 없는 유령 값으로 판단함
```

### 2. Non-Repeatable Read

T1이 같은 행을 두 번 읽는 사이 T2가 값을 바꾸고 커밋해, 두 결과가 달라진다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1
    participant DB as DB Server
    participant T2 as 트랜잭션 2
    Note over DB: 초기 A = 50000
    T1->>DB: BEGIN
    T1->>DB: SELECT A
    DB-->>T1: 50000
    T2->>DB: UPDATE A = 40000
    T2->>DB: COMMIT
    Note over DB: A = 40000 확정
    T1->>DB: SELECT A (같은 행 재조회)
    DB-->>T1: 40000
    Note over T1: ❌ 같은 트랜잭션, 같은 행인데 값이 다름
```

### 3. Phantom Read

T1이 같은 조건의 범위를 두 번 조회하는 사이 T2가 조건에 맞는 행을 INSERT해, 결과 행 수가 달라진다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1
    participant DB as DB Server
    participant T2 as 트랜잭션 2
    Note over DB: balance>10000 인 행: 2건
    T1->>DB: BEGIN
    T1->>DB: SELECT * WHERE balance>10000
    DB-->>T1: 2건 반환
    T2->>DB: INSERT balance=15000
    T2->>DB: COMMIT
    Note over DB: 조건 충족 행: 3건
    T1->>DB: SELECT * WHERE balance>10000 (재조회)
    DB-->>T1: 3건 반환 (유령 행 등장)
    Note over T1: ❌ 없던 행이 새로 나타남
```


---
## 4가지 표준 격리 수준으로 동시성 문제 해결

1. **READ UNCOMMITTED**: 거의 아무것도 막아주지 않아 가장 낮은 수준이며, 정합성 이슈가 많아 거의 사용되지 않는다.
2. **READ COMMITTED**: `COMMIT` 된 데이터만 읽을 수 있어 더티 리드(Dirty Read)를 방지한다. 오라클, SQL Server 등 많은 데이터베이스의 기본 격리 수준이다.
3. **REPEATABLE READ**: 한 트랜잭션 안에서는 데이터의 일관된 조회를 보장해 준다. MySQL의 InnoDB 스토리지 엔진이 사용하는 기본 격리 수준이다.
4. **SERIALIZABLE**: 동시성 문제를 완벽하게 차단하는 가장 엄격한 수준이며, 트랜잭션을 거의 순서대로 실행시켜 동시 처리 성능이 가장 낮다.

### 1. READ UNCOMMITTED

스냅샷 없이 행 데이터를 읽어서 아무것도 막지 못해 Dirty Read가 발생한다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1
    participant DB as DB Server
    participant T2 as 트랜잭션 2 (RU)
    Note over DB: 초기 A = 50000
    T1->>DB: UPDATE A = 40000 (미커밋)
    T2->>DB: SELECT A
    Note over DB: 스냅샷 없이 최신(미커밋) 읽음
    DB-->>T2: 40000
    Note over T2: ❌ Dirty Read 그대로 발생
    T1->>DB: ROLLBACK
```

### 2. READ COMMITTED

**스냅샷을 매 SELECT마다 새로 잡는다**. 그래서 첫 조회와 두 번째 조회 사이에 다른 트랜잭션이 값을 바꾸고 커밋하면, 두 번째 조회는 **새 스냅샷**으로 그 최신 커밋을 반영해버린다. 이를 통해 Dirty Read를 방지한다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1 (RC)
    participant DB as DB Server
    participant T2 as 트랜잭션 2
    Note over DB: 초기 A = 50000
    T1->>DB: SELECT A
    Note over DB: 커밋된 값만 (매번 새 스냅샷)
    DB-->>T1: 50000
    T2->>DB: UPDATE A = 40000
    T2->>DB: COMMIT
    T1->>DB: SELECT A (재조회)
    Note over DB: 새 스냅샷 → 최신 커밋 반영
    DB-->>T1: 40000
    Note over T1: ✅ Dirty Read 없음 / ❌ Non-Repeatable 발생
```

### 3. REPEATABLE READ

메커니즘은 READ COMMITTED와 같은 MVCC 스냅샷인데, **스냅샷을 잡는 시점이 다르다.** 매번 새로 잡는 게 아니라, **트랜잭션 내 첫 일관된 읽기 때 잡은 스냅샷 하나를 트랜잭션이 끝날 때까지 유지**한다. 이를 통해 Non-Repeatable Read까지 방지한다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1 (RR)
    participant DB as DB Server
    participant T2 as 트랜잭션 2
    Note over DB: 초기 A = 50000
    T1->>DB: SELECT A (첫 스냅샷 고정)
    DB-->>T1: 50000
    T2->>DB: UPDATE A = 40000
    T2->>DB: COMMIT
    Note over DB: A = 40000 확정
    T1->>DB: SELECT A (재조회)
    Note over DB: 첫 스냅샷 기준 → 40000 비가시
    DB-->>T1: 50000 (처음과 동일)
    Note over T1: ✅ Non-Repeatable Read 방지
```

### 4. SERIALIZABLE

앞선 3개의 수준은 읽기 방식을 조절했지만, SERIALIZABLE은 **읽기에 락을 입히는** 방식을 얹는다. 일반 `SELECT`를 `SELECT ... FOR SHARE`로 암묵 변환해 읽는 행에 공유락을 건다.

이렇게 하면 **내가 읽은 데이터를 내 트랜잭션이 끝날 때까지 다른 트랜잭션이 수정/삭제하지 못하고**, 범위 조회의 경우 그 범위에 다른 트랜잭션이 새 행을 **INSERT하지도 못한다.** 읽기와 쓰기가 양방향으로 직렬화되어, 동시 실행이 순차 실행과 같아져서 Dirty/Non-Repeatable/Phantom Read 모두 방지한다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1 (Serializable)
    participant DB as DB Server
    participant T2 as 트랜잭션 2
    Note over DB: balance>10000 인 행: 2건
    T1->>DB: SELECT * WHERE balance>10000
    Note over DB: 🔒 범위에 Next-Key Lock (gap 포함)
    DB-->>T1: 2건
    T2->>DB: INSERT balance=15000
    Note over DB: ⏳ gap에 막힘 → T1 끝까지 대기
    T1->>DB: SELECT * WHERE balance>10000 (재조회)
    DB-->>T1: 2건 (유령 행 없음)
    Note over T1: ✅ Phantom Read 방지
    T1->>DB: COMMIT
    Note over DB: 🔓 락 해제 → T2 INSERT 진행
```


---
## 동시성 문제에 따른 격리수준 정리

| 격리 수준            | 막는 문제                 | 핵심 동작                                       |
| ---------------- | --------------------- | ------------------------------------------- |
| READ UNCOMMITTED | (없음)                  | 안막음 (미커밋 값을 그대로 읽음)                         |
| READ COMMITTED   | Dirty Read            | 커밋된 것만 봄 (매 조회마다 새 스냅샷)                     |
| REPEATABLE READ  | + Non-Repeatable Read | 본 것을 고정 (첫 스냅샷 고정으로 재조회해도 동일)               |
| SERIALIZABLE     | + Phantom Read        | 본 것을 락으로 보호 (범위에 Next-Key Lock으로 INSERT 차단) |

아래로 갈수록 위 수준이 막던 것에 더해 하나씩 더 누적되어 막는다. 각 격리 수준에서 새로 차단하는 문제가 핵심이다.

>**MySQL의 격리 수준**
> InnoDB에서 기본 격리수준인 REPEATABLE READ는 표준보다 강하다. SERIALIZABLE에서 보인 Next-Key Lock에 의한 Phantom 방지는 MySQL의 InnoDB 엔진에서는 REPEATABLE READ에서도 대부분 작동한다. 

---
## 실무에서의 격리 수준 선택

### 기본 격리 수준 `REPEATABLE READ` 

특별한 이유가 없다면 MySQL의 기본 격리 수준인 `REPEATABLE READ` 를 그대로 사용하는 것을 권장한다. 트래픽이 매우 많고 단순 조회 위주의 웹 애플리케이션이라면 `READ COMMITTED` 을 고려할 수 있다.

`REPEATABLE READ` 는 데이터 정합성과 동시성 사이에서 매우 합리적인 균형을 제공한다. 한 트랜잭션이 시작되면 그 트랜잭션이 끝날 때까지 다른 트랜잭션의 변경 사항에 영향을 받지 않고 일관된 데이터를 조회할 수 있다. 심지어 MySQL의 InnoDB 엔진은 갭 락(Gap Lock) 덕분에 다른 데이터베이스라면 막지 못했을 팬텀 리드(Phantom Read)까지 대부분 막아주니, 웬만한 비즈니스 로직에서는 충분히 안정적이다.

### `READ UNCOMMITTED`로 낮추는 것을 고려하는 경우

제든 사라질 수 있는 '더러운' 데이터 (Dirty Data)를 읽는 것을 허용하므로 거의 사용 않한다. 이 때문에 데이터 정합성의 매우 심각한 문제가 발생한다.

MySQL을 포함한 현대의 데이터베이스들은 다양한 최적화 기법을 제공하기 때문에 다음 단계인 `READ COMMITTED` 와 성능 차이가 거의 나지 않는다. (약 0 ~ 3%)

**대용량 데이터에 대한 실시간 집계나 통계 작업을 수행**: 상품의 대략적인 평균 가격 추이와 같이 대용량 통계 데이터의 경향을 파악할때는 롤백되어도 영향을 거의 받지 않고 정합성이 중요하지 않으므로 `READ UNCOMMITTED`가 적절할수있다.

이를 통해 다른 트랜잭션이 특정 상품의 가격을 수정하는 동안 락을 기다리지 않고 즉각 데이터를 읽어올수있다. **하지만 대부분 실무에서 사용하는 것을 지양한다. 보통 데이터베이스를 복제한 Replica를 따로 구축해서 그곳에서 자유롭게 쿼리를 실행하는 것이 안정적이고 일반적인 방법이다.**


### `READ COMMITTED`를 고려해야 하는 경우

`READ COMMITTED`는 데이터 일관성보다 **성능과 동시성(Concurrency)** 이 더 중요한 환경에서 고려할 수 있는 격리 수준이다.

특히 약간의 데이터 비일관성(`Non-Repeatable Read`)을 허용할 수 있는 경우, 더 높은 처리량(Throughput)을 얻을 수 있다.

#### 적합한 경우

대부분의 웹 서비스는 '하나의 요청 = 하나의 짧은 트랜잭션' 형태로 동작한다. 

- 상품 목록 조회
- 게시글 조회
- 사용자 정보 조회
- 주문 내역 조회

위의 경우 하나의 트랜잭션이 매우 짧게 유지되므로 동일 트랜잭션 내에서 같은 `SELECT`를 여러 번 실행하는 경우가 드물다. 따라서 `Non-Repeatable Read`가 실제 문제로 이어질 가능성이 낮다.

#### 성능 향상 

이때, `READ COMMITTED`으로 낮추면 불필요한 락 사용이 줄어들어 다른 트랜잭션이 대기하는 시간이 감소한다. 이는 데이터베이스의 전체적인 처리량(Throughput) 향상으로 이어진다. 그래서 주요 DBMS들은 기본적으로 `READ COMMITTED`를 사용한다.

| DBMS                 | 기본 격리 수준        |
| -------------------- | --------------- |
| Oracle Database      | READ COMMITTED  |
| PostgreSQL           | READ COMMITTED  |
| Microsoft SQL Server | READ COMMITTED  |
| MySQL                | REPEATABLE READ |

일반적으로 높은 동시성 환경에서는 다음 정도의 성능 향상을 기대할 수 있다.

| 환경          | 예상 처리량 향상      |
| ----------- | -------------- |
| 일반적인 서비스    | 10% ~ 30%      |
| 락 경합이 심한 환경 | 30% 이상 가능      |
| 읽기 위주 서비스   | 차이가 크지 않을 수 있음 |

> 실제 성능 향상 폭은 애플리케이션의 쿼리 패턴, 데이터 경쟁 정도, 트랜잭션 길이에 따라 크게 달라진다.


### `SERIALIZABLE`을 고려해야 하는 경우

`SERIALIZABLE`은 데이터 정합성(Consistency)이 최우선이며, 아주 작은 데이터 불일치도 허용할 수 없는 환경에서 사용하는 가장 강력한 격리 수준이다.

#### 적합한 경우

절대적인 정합성이 필요한 업무는 `SERIALIZABLE` 설정을 고려해볼만하다.

* 여러 사용자가 동시에 하나의 은행 계좌에서 돈을 인출
* 초당 수십 건의 주문이 몰리는 한정 수량 상품의 재고를 차감하는 로직

#### 성능 저하

논리적으로는 모든 트랜잭션이 한 줄로 줄을 서서 처리되는 것과 유사하다. 동시성이 현저히 떨어져서 시스템 전체 성능에 병목이 될 가능성이 매우 높다. 따라서 `SERIALIZABLE` 은 정말 다른 방법이 없을 때 사용하는 최후의 수단으로 생각해야 한다.

> **실무에서는 `SERIALIZABLE`을 사용하는 대신 필요한 데이터에만 락을 적용하는 방식을 선호한다.**

* **비관적 락 (Pessimistic Lock)**: 특정 데이터를 조회하는 순간 락을 획득
	* 충돌 가능성이 높은 경우 유리
	- 즉시 락 획득
	- 데이터 정합성 보장
* **낙관적 락 (Optimistic Lock)**: 버전 번호를 이용하여 충돌 여부를 검사
	- 락을 거의 사용하지 않음
	- 동시성이 높음
	- 충돌 시 재시도 필요

```sql
-- 비관적 락(Pessimistic Lock)
SELECT *
FROM account
WHERE id = 1
FOR UPDATE;

-- 낙관적 락 (Optimistic Lock)
UPDATE account
SET balance = 5000,
    version = 6
WHERE id = 1
  AND version = 5;
```

---
## 실무에서 격리 수준 정리

1. REPEATABLE READ 또는 READ COMMITTED 사용  
2. 필요한 곳에만 비관/낙관적 락 적용  
3. 그래도 해결되지 않을 때 SERIALIZABLE 검토