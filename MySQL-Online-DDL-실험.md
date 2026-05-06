
## 1. `ALTER TABLE` 주의 사항 이론 설명 

`ALTER TABLE` 은 유용한 기능이지만, 조심해서 사용해야 한다. 수백만, 수천만 건의 데이터가 들어있는 **거대한 테이블의 구조를 변경하는 작업은 엄청나게 많은 시간과 시스템 자원**을 소모한다. **작업중에는 테이블이 락으로 인해 잠겨서 서비스가 일시적으로 멈출 수도 있다.** 

따라서 실무에서는 사용자가 적은 **새벽 시간**을 이용해 점검 시간에 맞춰 작업하는 것이 일반적이다. **예를들면 주문 테이블에 `ALTER TABLE` 명령을 내린다면 주문이 안될수도있다. 데이터베이스에서 해당 작업을 모두 수행할때까지 외부에서 들어오는 주문 테이블 관련 쿼리를 모두 막아버릴수있기 때문이다.**

**참고로 최신 버전의 MySQL에서는 열을 추가하는 것 정도는 실시간으로 적용해도 크게 문제가 되지는 않는다.** 그래도 대부분의 라이브 변경 작업은 데이터베이스 버전에 맞는 매뉴얼을 확인한 다음에 **어느정도 잠금이 발생하는지, 라이브 상황에 수행할 수 있는지 확인한 다음에 실행하는 것을 권장**한다. **즉, 테스트 후 라이브 서버에 적용한다.**

그러므로 다량의 트래픽이 발생하는 상황에서 `ALTER TABLE`을 적용하면 락이 걸리는지? 서비스 장애가 얼마나 발생하는지? 확인하기 위해서 실험을 수행하였다.

---
## 2. 라이브 서버 컬럼 추가 / 삭제 / 타입 변경 실험

[[MySQL Online DDL 실험 보고서 (5M건)]]: 대량의 데이터를 적재하고 다량의 트래픽을 발생 도중에 `ALTER TABLE`로 인한 서비스 장애가 어느정도 발생하는지 관측해본다.

---
## 3. ALTER TABLE(DDL) 알고리즘 정리

MySQL의 ALTER TABLE은 작업 종류에 따라 COPY, INPLACE, INSTANT 중 하나의 DDL 알고리즘으로 수행된다. 

MySQL이 가능한 알고리즘을 자동으로 고른다고한다. 보통 가능한 경우 INSTANT를 먼저 시도하고, 안 되면 INPLACE, 그것도 안 되면 COPY 쪽으로 간다.

| SQL                                          | 기본 예상 알고리즘                | 발생 락                                      | DML 영향                              |
| -------------------------------------------- | ------------------------- | ----------------------------------------- | ----------------------------------- |
| ADD COLUMN ... NULL DEFAULT 'UNKNOWN'        | 보통 INSTANT                | 짧은 exclusive metadata lock                | 보통 DML(`INSERT, UPDATE, DELETE`) 가능 |
| ADD COLUMN ... NOT NULL                      | 보통  INSTANT 가능, 조건에 따라 다름 | 짧은 exclusive metadata lock                | 보통 DML 가능, 단 기본값/SQL mode 주의        |
| MODIFY COLUMN order_id BIGINT AUTO_INCREMENT | COPY 또는 테이블 rebuild 필요    | 긴 metadata lock, 또는 shared/exclusive lock | DML 막힐 가능성 큼                        |

| 알고리즘 구분 | 데이터 복사           | 속도    | DML 동시성 | 운영 위험 |
| ------- | ---------------- | ----- | ------- | ----- |
| COPY    | 많음               | 느림    | 낮음      | 큼     |
| INPLACE | 없거나 일부 재구성       | 중간    | 보통 가능   | 중간    |
| INSTANT | 없음, metadata만 변경 | 매우 빠름 | 가능      | 낮음    |

### ALGORITHM=INSTANT

#### 컬럼 추가

```mysql
ALTER TABLE orders ADD COLUMN payment_method VARCHAR(50) NULL DEFAULT 'UNKNOWN', ALGORITHM=INSTANT; -- 명시적으로 알고리즘 설정 가능
```

가장 가벼운 방식이며, 특징은 다음과 같다.

- 실제 행 데이터를 건드리지 않고 metadata만 바꿈
- 매우 빠름
- concurrent DML 가능
- 단, 실행 순간에 짧은 metadata lock은 필요할 수 있음
- 모든 ALTER가 지원되는 것은 아님

다만 모든 컬럼 추가는 INSTANT로 되는 건 아니다. 이럴 때는 INPLACE나 COPY가 필요할 수 있고, 그 경우 훨씬 무거워진다.
* 컬럼을 중간 위치에 추가하는 경우
* 추가하는 컬럼 정의가 복잡한 경우

#### 컬럼 삭제

```mysql
ALTER TABLE orders
DROP COLUMN payment_method, ALGORITHM=INSTANT; -- 명시적으로 알고리즘 설정 가능
```

가장 가벼운 방식이며, 특징은 다음과 같다.
- 실제 모든 행을 즉시 다시 쓰지 않음
- metadata에서 컬럼을 제거한 것처럼 처리
- 매우 빠름
- DML 동시성 가능
- 짧은 metadata lock은 필요함


다만 모든 컬럼 삭제가 INSTANT로 되는 건 아니다. 이럴 때는 INPLACE나 COPY가 필요할 수 있고, 그 경우 훨씬 무거워진다.
- 삭제하려는 컬럼이 인덱스에 포함되어 있음
- 외래 키 제약에 사용됨


### ALGORITHM=COPY

```mysql
ALTER TABLE orders MODIFY COLUMN order_id BIGINT AUTO_INCREMENT, ALGORITHM=COPY; -- 명시적으로 알고리즘 설정 가능
```

가장 무거운 방식이며, 다음 절차로 진행된다.

1. 새 구조의 임시 테이블을 만든다.
2. 기존 데이터를 새 테이블로 복사한다.
3. 기존 테이블과 교체한다.

특징은 다음과 같다.

- 테이블 데이터가 많으면 오래 걸림
- 추가 디스크 공간이 많이 필요함
- 보통 concurrent DML, 즉 동시에 INSERT/UPDATE/DELETE가 어렵거나 막힘
- 운영 중 실행하기 가장 부담 큼

수백만 ~ 수천만 데이터가 적재된 orders 테이블에서 `INT` -> `BIGINT` 변경은 상황에 따라 테이블 재구성이 필요해서 매우 무거운 작업이 될 수 있다.

---
## 4.  `ALTER TABLE` 컬럼 추가/삭제 전략 생각해보기 


다음과 같이 컬럼 추가나 삭제에 큰 비용이 드는 특이사항이 아니라면 `INSTANT` DDL 알고리즘이 적용되기 때문에 트래픽 낮은 시간에 적용하면 문제가 발생하지는 않을것이다.
* 추가하거나 삭제하려는 컬럼이 인덱스에 포함되어 있음
- 외래 키 제약에 사용됨
- 컬럼 정의가 복잡한 경우

MySQL은 `NOT NULL` 컬럼 추가 시 기존 행에 타입별 암묵적 기본값을 자동으로 채운다.

```mysql
ALTER TABLE orders
ADD COLUMN payment_method VARCHAR(50) NOT NULL;

0 row(s) afected Records: 0  Duplicates: 0  Warnings: 0
```

| 타입       | 암묵적 기본값             |
| -------- | ------------------- |
| VARCHAR  | '' (빈 문자열)          |
| INT      | 0                   |
| DATETIME | 0000-00-00 00:00:00 |
### 1. 컬럼을 NULL 허용으로 추가 or 기본값으로 초기화

하지만 빈 문자열이나 0이 **비즈니스적으로 유효한 값이 아니라면 문제가 발생**한다.  위의 예시에서 `grade` 빈 문자열을 유효한 값이 아니면 `NULL` 값이어야한다. 따라서 `NULL`값을 허용하게끔 컬럼을 추가한다.
```mysql
ALTER TABLE customers
ADD COLUMN payment_method VARCHAR(50) NULL; -- NULL 생략 가능

ALTER TABLE customers
ADD COLUMN payment_method VARCHAR(50) NULL DEFAULT 'UNKNOWN';
```

### 2. 기존 데이터 업데이트

컬럼을 NULL 허용으로 추가했을시, 비지니스에서 유효한 값을 채울수 있다면 트래픽이 적은시간대에 데이터를 업데이트한다.
```mysql
UPDATE orders
SET payment_method = 'UNKNOWN'
WHERE payment_method IS NULL;
```

### 3. 애플리케이션에서 해당 컬럼 값을 저장하도록 배포 

만일, 전화번호 phone 같은 컬럼이 추가되었다면 사용자에게 컬럼 값을 받으므로 애플리케이션에서 해당 값을 저장하도록 배포한다.

### 4. 나중에 NOT NULL 제약 추가

`NULL` 값이 오면 안되는 컬럼의 경우에는 트래픽이 적을때 제약 추가한다.
 ```mysql
 ALTER TABLE customers MODIFY COLUMN phone VARCHAR(20) NOT NULL;
 ```

---
## 5. 운영시 컬럼 타입 변경은 어떻게 수행하여야할까?

운영에서 컬럼 타입 변경은 보통 **직접 `MODIFY COLUMN` 한 번으로 처리하지 않는 것이 안전하다.** 특히 큰 테이블, 트래픽이 있는 테이블, PK/FK 컬럼이면 더 조심해야 한다.

예를 들어 아래 SQL은 위험한 편이다.

```sql
ALTER TABLE orders
MODIFY COLUMN order_id BIGINT AUTO_INCREMENT;
```

이 작업은 테이블 rebuild가 필요할 수 있고, 오래 걸리는 metadata lock이나 DML blocking이 발생할 수 있다.

운영에서는 보통 **expand → backfill → dual write/read switch → contract** 방식으로 진행한다.

### 1. 새 컬럼을 추가한다.

```sql
ALTER TABLE orders
ADD COLUMN order_id_bigint BIGINT NULL,
ALGORITHM=INSTANT;
```

### 2. 기존 값을 조금씩 복사한다.

```sql
UPDATE orders
SET order_id_bigint = order_id
WHERE order_id_bigint IS NULL
LIMIT 1000;
```

이 작업을 배치로 반복한다. 한 번에 전체 데이터를 업데이트하면 락, undo log, replication lag가 커질 수 있다.

### 3. 애플리케이션을 수정해서 새 컬럼에도 같이 쓰도록 한다.

예를 들어 새 주문을 만들 때 기존 `order_id`뿐 아니라 `order_id_bigint`도 채우게 한다. 이 단계가 **dual write**이다.

### 4. 데이터를 검증한다.

```sql
SELECT COUNT(*)
FROM orders
WHERE order_id_bigint IS NULL;
```

```sql
SELECT COUNT(*)
FROM orders
WHERE order_id_bigint <> order_id;
```

### 5. 읽기 기준을 새 컬럼으로 전환한다.

애플리케이션 코드에서 `order_id` 대신 `order_id_bigint`를 사용하도록 변경한다.

### 6. 제약조건과 인덱스를 새 컬럼에 추가한다.

```sql
ALTER TABLE orders
ADD INDEX idx_orders_order_id_bigint (order_id_bigint),
ALGORITHM=INPLACE,
LOCK=NONE;
```

### 7. 충분히 안정화한 뒤 기존 컬럼을 제거하거나 이름을 변경한다.

```sql
ALTER TABLE orders
DROP COLUMN order_id;
```

다만 `order_id`가 **Primary Key + AUTO_INCREMENT**라면 훨씬 까다롭다. 이 경우는 단순히 새 컬럼 추가만으로 끝나지 않고 다음 내용을 함께 고려해야 한다.

- PK 변경
- FK 참조 변경
- 애플리케이션 참조 변경
- 인덱스 재구성
- 배포 순서
- 롤백 전략

이런 경우 실무에서는 보통 아래 방법 중 하나를 사용한다.

- `pt-online-schema-change`
- `gh-ost`
- MySQL Online DDL 가능 여부 검토
- replica에서 변경 후 승격
- 신규 테이블 생성 후 점진적 마이그레이션
- 서비스 점검 시간에 변경

특히 `INT -> BIGINT` PK 확장은 흔한 운영 이슈다. 큰 테이블에서는 `gh-ost`나 `pt-online-schema-change` 같은 온라인 스키마 변경 도구를 많이 사용한다.

결론은 다음과 같다.

> 운영 중 컬럼 타입 변경은 직접 `ALTER MODIFY`로 처리하지 않고, 새 컬럼 추가 → 배치 백필 → 애플리케이션 전환 → 검증 → 기존 컬럼 정리 순서로 나누어 수행하는 것이 안전하다.

작은 테이블이거나 점검 시간이 확보되어 있으면 단순 `ALTER`도 가능하다. 하지만 주문 테이블 같은 핵심 테이블은 단계를 나누어 진행하는 쪽이 훨씬 안전하다.