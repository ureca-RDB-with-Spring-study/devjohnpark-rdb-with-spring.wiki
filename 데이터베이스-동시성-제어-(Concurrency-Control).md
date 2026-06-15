## 동시성 제어 (Concurrency Control)

**시나리오**: A는 50000원 B는 20000원이 있다. A가 B에게 1만원을 이체하는 트랜잭션(T1)을 실행 중이다.`UPDATE`로 A의 잔고는 4만원으로 바뀌었지만, 아직 `COMMIT` 은 하지 않아 B의 잔고는 2만원인 '중간 상태'다.

```mermaid
sequenceDiagram

participant T1 as 트랜잭션 1 (이체)

participant DB as DB Server

participant T2 as 트랜잭션 2 (총잔고 계산)

Note over T1,T2: ❌ 격리성 없음 (READ UNCOMMITTED, Dirty Read 발생)

T1->>DB: BEGIN TRANSACTION

T2->>DB: BEGIN TRANSACTION

Note over DB: 초기 상태 A = 50000, B = 20000

T1->>DB: UPDATE accounts SET balance = 40000<br/>WHERE account_id = 'A'

Note over DB: 🔒 A 행에 배타락(X Lock) 획득<br/>다른 트랜잭션 UPDATE 불가

DB-->>T1: A 잔고 50000 → 40000 변경 (미커밋)

Note over T1: 아직 B에 입금 전<br/>COMMIT 안된 중간 상태

T2->>DB: SELECT SUM(balance) FROM accounts

Note over DB: READ UNCOMMITTED → 스냅샷 없이<br/>최신 버전(미커밋 포함) 그대로 읽음

DB-->>T2: A = 40000 (미커밋), B = 20000<br/>총잔고 = 60000 반환

Note over T2: 실제 확정 총잔고는 70000 이지만<br/>60000 이라는 잘못된 결과 → Dirty Read 발생

T1->>DB: UPDATE accounts SET balance = 30000<br/>WHERE account_id = 'B'

Note over DB: 🔒 B 행에 배타락(X Lock) 획득

T1->>DB: COMMIT

Note over DB: 🔓 A, B 행 배타락 해제

DB-->>T1: A = 40000, B = 30000 확정

Note over T1,T2: ✅ 격리성 있음 (READ COMMITTED)

T1->>DB: BEGIN TRANSACTION

T2->>DB: BEGIN TRANSACTION

Note over DB: 초기 상태 A = 50000, B = 20000

T1->>DB: UPDATE accounts SET balance = 40000<br/>WHERE account_id = 'A'

Note over DB: 🔒 A 행에 배타락(X Lock) 획득<br/>다른 트랜잭션 UPDATE 불가

DB-->>T1: A 잔고 50000 → 40000 변경 (미커밋)

Note over T1: 아직 B에 입금 전<br/>COMMIT 안된 중간 상태

T2->>DB: SELECT SUM(balance) FROM accounts

Note over DB: 일반 SELECT는 락을 보지 않음<br/>스냅샷(Read View) 기준으로 T1의 변경이 보이는지 판단<br/>T1은 아직 COMMIT 전이므로 현재 버전은 보이지 않음<br/>Undo Log에서 커밋된 이전 버전 A = 50000 재구성 후 반환

DB-->>T2: A = 50000 (커밋 전 원본), B = 20000<br/>총잔고 = 70000 반환

Note over T2: 스냅샷에 보이는 커밋된 버전을 읽음<br/>정확한 총잔고 70000 → Dirty Read 없음

T1->>DB: UPDATE accounts SET balance = 30000<br/>WHERE account_id = 'B'

Note over DB: 🔒 B 행에 배타락(X Lock) 획득

T1->>DB: COMMIT

Note over DB: 🔓 A, B 행 배타락 해제

DB-->>T1: A = 40000, B = 30000 확정
```


### 동시성 제어를 위한 Lock과 MVCC 

MySQL InnoDB 동시성 제어는 Lock과 MVCC를 사용한다.

### Lock / MVCC 적용 쿼리 예시

```mysql
-- 락 없는 읽기 (MVCC): 스냅샷 데이터 반환
SELECT balance FROM accounts WHERE account_id = 'A';

-- 락 있는 읽기: 현재 최신 데이터 반환
SELECT balance FROM accounts WHERE account_id = 'A' FOR SHARE;  -- 공유락
SELECT balance FROM accounts WHERE account_id = 'A' FOR UPDATE; -- 배타락
```

* 일반 `SELECT`는 Lock 없이 MVCC 스냅샷에서 읽는 **consistent (nonlocking) read**를 수행한다. 
* 반면 `SELECT ... FOR UPDATE` / `FOR SHARE` 같은 **locking read**는 스냅샷을 우회해 가장 최근 커밋된 버전을 읽고 락을 획득한다.

---
## Lock

| 락 종류 | 영문                      | 획득 시점                        | 다른 트랜잭션 읽기 | 다른 트랜잭션 쓰기 |
| ---- | ----------------------- | ---------------------------- | ---------- | ---------- |
| 공유락  | Shared Lock (S Lock)    | `SELECT FOR 서SHARE`          | ✅ 가능       | ❌ 불가       |
| 배타락  | Exclusive Lock (X Lock) | `UPDATE`, `DELETE`, `INSERT` | ❌ 불가       | ❌ 불가       |

* **공유락(Shared Lock)**: 한 트랜잭션이 데이터를 읽는 동안 다른 트랜잭션이 쓰지 못하도록 차단하는 락
* **베타락(Exclusive Lock)**: 한 트랜잭션이 데이터를 쓰기하는 동안 다른 트랜잭션이 읽거나 쓰지 못하도록 차단하는 락

이렇게 Lock 방식은 아래처럼 읽기와 쓰기가 끊임없이 서로를 기다리다가 동시성이 급격히 떨어진다. 

---
## MVCC (Multi-Version Concurrency Control)

1. MySQL InnoDB의 MVCC 구현 방식은 **쓰기시 데이터를 변경하기전에 이전 버전을 Undo Log에 남겨둔다.** 
2. 이후 트랜잭션 내에서 읽기시 스냅샷(Read View) 를 생성한다. 
3. 쓰기 작업시 행이 잠기지만 읽기는 막히지 않고 스냅샷 시점에 맞는 버전을 Undo Log에서 읽을수있다.

이를 통해 '**읽기와 쓰기가 서로 덜 막히게**' 해서 동시성을 높일수있다.
* 같은 행에 대해 쓰기 트랜잭션이 열려 있어도, 다른 트랜잭션이 그 행을 읽을 수 있다.
* 같은 행에 대해 읽기 트랜잭션이 열려 있어도, 다른 트랜잭션이 그 행을 쓸 수 있다.

### MVCC의 이점과 원리 요약 

이밖에 동시성 뿐만 아니라 여러 핵심 이점이 있다.

| MVCC 이점   | 원리                        |
| --------- | ------------------------- |
| 1. 동시성 향상 | 읽기가 락을 걸리지 않아 쓰기와 동시에 진행  |
| 2. 일관된 읽기 | 스냅샷 기준으로 커밋된 데이터만 가시성     |
| 3. 데드락 감소 | 읽기가 락 경쟁에서 빠져 순환 대기 고리 차단 |

### MVCC 원리

MVCC의 읽기는 “현재 DB 상태”를 무조건 보는 게 아니라 **현재 트래잭션의 스냅샷(read view) 기준으로 볼 수 있는 버전**을 찾는 과정이다.

**격리 수준에 따라 트랜잭션내에서 읽기시 스냅샷 시점이 다르다.** 격리 수준에 따라 돌아가는 과거 시점이 달라지기 때문이다.
- **REPEATABLE READ**: 처음 SELECT 시점 스냅샷 유지
- **READ COMMITTED**: SELECT마다 스냅샷 생성

```text
1. trx 100: value='A' 생성/수정 후 COMMIT
2. trx 150: value='B' 생성/수정 후 COMMIT

3. trx 180: 실행 중, 아직 COMMIT 안 함 (쓰기)
4. trx 190: 실행 중, 아직 COMMIT 안 함 (쓰기)
5. trx 200: 실행 중, 아직 COMMIT 안 함 (쓰기)

6. T1: SELECT 실행
-> ReadView 생성 
	- REPEATABLE READ: 처음 SELECT 시점 스냅샷 유지
	- READ COMMITTED: SELECT마다 스냅샷 생성
-> 실행 중인 trx 목록: 스냅샷 생성 당시 아직 실행 중이던 트랜잭션 ID 목록 (180, 190, 200)
	- 이미 끝난 trx = 180보다 작은 trx_id는 무조건 보임 (100, 150)
-> 앞으로 새로 발급될 트랜잭션 ID의 하한선: low_limit_id = 205
	- 다음 trx_id 후보 = 205 이상 trx_id는 무조건 안 보임

7. trx 205: value='C' 생성/수정
8. trx 300: value='D' 생성/수정
```

**ReadView 생성시 가시성 기준**
* 실행 중인 `trx` 목록 (180, 190, 200): 목록의 `trx_id`값보다 작아야 보임
* 가시성인 `trx` 목록 (100, 150): 180보다 작은 `trx_id`는 무조건 보임
* 비가시성인 `trx` 목록 (205, 300): 트랜잭션 ID의 하한선인 `low_limit_id = 205` 이상의 `trx_id`는 안보임 

`UPDATE`가 발생하면 InnoDB는 최신 행을 바꾸고, 이전 버전은 `undo log`로 복원 가능하게 남긴다. 일반 `SELECT`시 생성된 `ReadView`와 `undo log`에서 각 행의 `DB_TRX_ID`를 비교한다. 그래서 최신 버전이 보이면 바로 반환하고 보이지않다면 `DB_ROLL_PTR`를 따라 undo log에서 과거 버전을 재구성한다.

```text
[T1의 ReadView 기준]
- trx 300 안 보임
- trx 205 안 보임
- trx 150 보임 (보이므로 즉각 반환)
- trx 100 보임
  
[Undo log chain]
현재 행, clustered index
id=1, value='D', DB_TRX_ID=300, DB_ROLL_PTR -> undo#3
-> 300 
-> 205 이상, T1 ReadView 기준 안 보임

undo#3
이전 버전: value='C', DB_TRX_ID=205, DB_ROLL_PTR -> undo#2
-> 205
-> 205 이상, T1 ReadView 기준 안 보임

undo#2
이전 버전: value='B', DB_TRX_ID=150, DB_ROLL_PTR -> undo#1
-> 150
-> 180 미만, T1 ReadView 기준 보임
-> value='B' 반환
```

>**Undo Log**: "변경 이전 모습은 이랬다"는 이전 버전 기록이다. 앞서 본 MVCC에서는 **현재 트랜잭션의 스냅샷(READ VIEW) 기준으로 볼 수 있는 버전을 찾아서 일관된 읽기**에 쓰이고, 복구(ROLLBACK) 시에는 **현재 트랜잭션이 수행한 변경을 취소해서** 변경전 상태를 찾아 되돌리는데 쓰인다.


#### Undo Chain이 길어지는 원인

undo log 체인(버전 체인)이 길어지는 건 결국 "오래된 버전을 만들어내는 속도"가 "purge가 제거하는 속도"를 앞지를 때 발생한다.
1. **오래 살아있는 트랜잭션**: 트랜잭션이 길게 열려 있으면 그보다 이후에 생긴 이전 버전들을 "현재 트랜잭션이 볼 수도 있으니" 제거할 수 없다. 한 줄짜리 SELECT라도 트랜잭션이 수십 분 열려 있으면 그 사이 다른 모든 변경의 옛 버전이 쌓인다.
2. **동일 row에 대한 잦은 갱신(hot row)**: 동일 레코드를 짧은 시간에 반복 UPDATE하면 갱신할 때마다 새 버전이 체인에 추가된다.
3. **purge 스레드가 부하를 못 따라감**: `innodb_purge_threads`가 너무 적거나, 쓰기 부하가 매우 높아 정리가 생성을 못 따라가면 history list length가 계속 증가한다. 이때는 트랜잭션이 짧아도 누적될 수 있다.

#### Undo Chain가 길어지면 발생하는 문제

1. **읽기 성능 저하**: MVCC 읽기는 자신의 read view에 맞는 버전을 찾을 때까지 N개의 체인을 거슬러 올라가 이전 버전을 재구성(reconstruct) 해야 한다. 문제는 이게 단순 조회뿐 아니라 인덱스 탐색에도 영향을 준다. 세컨더리 인덱스로 찾은 레코드가 현재 트랜잭션에 보이는 버전인지 확인하려면 클러스터 인덱스로 가서 버전 체인을 따라가야 하는 경우가 많다. 그래서 "갑자기 특정 쿼리만 느려졌다"는 증상이 자주 hot row의 긴 체인 때문에 생긴다. 같은 쿼리가 어제는 1ms였다가 오늘 수백 ms가 될수있다.
2. **공간 부족**: 옛 버전들이 purge되지 못하고 쌓이면 undo 테이블스페이스가 계속 커진다. MySQL 8.0 기준 별도 undo tablespace 파일이 수십 GB까지 부풀어 오르는 일이 실제로 발생한다. 여기서 골치 아픈 건, 장기 트랜잭션이 끝나도 디스크가 바로 줄지 않는다는 점이다. purge가 밀린 분량을 따라잡아야 하고, 파일 자체의 축소(truncate)는 또 별도 조건이 맞아야 일어난다. 그래서 한 번 부풀면 회복에 시간이 걸린다.

이러한 문제를 막기위해서 **장기 트랜잭션 모니터링**과 **History list length 알람**을 미리 걸어둘수있다.

### 1. 동시성 향상: 읽기와 쓰기가 서로를 차단하지 않음

읽기가 락을 잡지 않아, 쓰기와 읽기 간에 동시에 진행되어도 둘 다 대기하지 않는다.

#### 동일 행 쓰기 중 읽기 가능

```mermaid

sequenceDiagram

participant T1 as 트랜잭션 1 (쓰기, 먼저 시작)

participant DB as DB Server

participant T2 as 트랜잭션 2 (읽기, 나중에 옴)

Note over DB: 초기 A = 50000 (DB_TRX_ID = T0, 커밋됨)

T1->>DB: BEGIN

T1->>DB: UPDATE accounts SET balance=40000 WHERE id='A'

Note over DB: 🔒 A 행에 X락 획득<br/>최신=40000(T1), 이전 50000은 Undo Log에

DB-->>T1: 변경 완료 (미커밋, 락 계속 보유)

T2->>DB: BEGIN

T2->>DB: SELECT balance WHERE id='A'

Note over DB: 일반 SELECT → X락 보지도 않음<br/>스냅샷 기준 T1 미커밋 → 최신 비가시<br/>Undo Log에서 이전 버전 복원

DB-->>T2: 50000 반환 (대기 없음!)

Note over T1,T2: ✅ T1은 X락 쥔 채 작업 계속, T2는 막힘 없이 읽음<br/>= 쓰기가 열려 있어도 읽기 가능

T1->>DB: COMMIT

Note over DB: 🔓 X락 해제, A=40000 확정

```


#### 동일 행 읽기 중 쓰기 가능

```mermaid
sequenceDiagram

participant T1 as 트랜잭션 1 (읽기, 먼저 시작)

participant DB as DB Server

participant T2 as 트랜잭션 2 (쓰기, 나중에 옴)

Note over DB: 초기 A = 50000 (DB_TRX_ID = T0, 커밋됨)

T1->>DB: BEGIN

T1->>DB: SELECT balance WHERE id='A'

Note over DB: 일반 SELECT → 락 안 잡음<br/>스냅샷 확보, 50000 읽음

DB-->>T1: 50000 반환

Note over T1: 트랜잭션 계속 열려 있음<br/>(락 보유 없음)

T2->>DB: BEGIN

T2->>DB: UPDATE accounts SET balance=40000 WHERE id='A'

Note over DB: A 행에 X락 요청<br/>→ 걸린 락 없음 (T1이 안 잡았으니까)

DB-->>T2: 🔒 X락 즉시 획득, 40000 변경 (대기 없음!)

Note over T1,T2: ✅ T1은 계속 읽기 상태, T2는 막힘 없이 씀<br/>= 읽기가 열려 있어도 쓰기 가능

T2->>DB: COMMIT

Note over DB: 🔓 X락 해제, A=40000 확정
```

### 2. 일관된 읽기(consistent read) 보장: 자기 스냅샷 시점의 데이터를 봄

다른 트랜잭션이 동시에 데이터를 바꿔도, 각 트랜잭션은 자기 스냅샷 기준의 일관된 시점 데이터를 본다.

#### Dirty Read 방지

T2가 미커밋 변경(40000)을 읽지 않고, 커밋된 값(50000)을 본다.


```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1 (읽기)
    participant DB as DB Server
    participant T2 as 트랜잭션 2 (쓰기)
    Note over DB: 초기 A = 50000 (커밋됨)
    T1->>DB: BEGIN
    T2->>DB: BEGIN
    T2->>DB: UPDATE A = 40000 (미커밋)
    Note over DB: 🔒 X락, 이전 50000은 Undo Log에
    T1->>DB: SELECT A (일반)
    Note over DB: 스냅샷 기준 T2 미커밋 → 40000 비가시<br/>Undo Log에서 커밋된 50000 복원
    DB-->>T1: 50000 반환
    Note over T1: ✅ 미커밋 값(40000) 안 봄 = Dirty Read 방지
    T2->>DB: ROLLBACK
    Note over DB: A = 50000 (만약 T1이 40000 봤다면 유령 값이 됐을 것)
```


#### Non-Repeatable Read 방지

T1이 같은 행을 두 번 읽는 사이 T2가 바꾸고 커밋해도, T1은 첫 스냅샷 기준 같은 값을 본다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1 (읽기, RR)
    participant DB as DB Server
    participant T2 as 트랜잭션 2 (쓰기)
    Note over DB: 초기 A = 50000
    T1->>DB: BEGIN
    T1->>DB: SELECT A (첫 스냅샷 고정)
    DB-->>T1: 50000
    T2->>DB: UPDATE A = 40000
    T2->>DB: COMMIT
    Note over DB: A = 40000 확정
    T1->>DB: SELECT A (같은 트랜잭션 내 재조회)
    Note over DB: 첫 스냅샷 기준 → 40000 비가시
    DB-->>T1: 50000 (처음과 동일)
    Note over T1: ✅ 두 번 읽어도 같은 값 = Non-Repeatable Read 방지
    T1->>DB: COMMIT
```


### 3. 롤백 지원: Undo Log가 읽기 일관성과 복원에도 쓰임

A가 B에게 1만원 이체 중, B 입금 단계에서 오류가 나 트랜잭션 전체를 되돌리기위해 이전 버전(Undo Log)로 A와 B 모두 원래 값으로 복원한다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1 (이체)
    participant DB as DB Server
    participant U as Undo Log
    Note over DB: 초기 A = 50000, B = 20000
    T1->>DB: BEGIN
    T1->>DB: UPDATE A = 40000 (출금)
    DB->>U: A 이전 버전 50000 보관
    T1->>DB: UPDATE B = ... (입금 시도)
    Note over DB,T1: ❌ 오류 발생 (제약 위반/장애 등)
    T1->>DB: ROLLBACK
    U->>DB: A를 50000으로 복원
    Note over DB: ✅ A = 50000, B = 20000 (이체 전으로 원복)
    Note over U: 읽기 일관성에 쓰던 Undo Log가 롤백 복원에도 그대로 사용됨
```

### 4. 데드락 감소: 읽기가 락 경쟁에서 빠짐

락 기반에서는 읽기끼리도 X락을 기다리며 순환 대기(교착)가 생기지만, MVCC에서는 읽기가 락을 안 잡아 그 고리가 끊긴다.

#### Lock만 사용 시: 데드락 발생

읽기마저 락을 기다리다 서로 맞물려 교착 상태에 빠진다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1
    participant DB as DB Server
    participant T2 as 트랜잭션 2
    T1->>DB: UPDATE A
    Note over DB: 🔒 A 락 획득
    T2->>DB: SELECT A
    Note over DB: ⏳ A 락 대기 (읽기도 락 필요)
    T2->>DB: UPDATE B
    Note over DB: 🔒 B 락 획득
    T1->>DB: SELECT B
    Note over DB: ⏳ B 락 대기
    Note over T1,T2: ❌ T1은 B를, T2는 A를 기다림 → 데드락
```

#### MVCC 사용 시: 데드락 없음

읽기가 락을 잡지 않아 대기 자체가 사라지고, 순환 고리가 생기지 않는다.

```mermaid
sequenceDiagram
    participant T1 as 트랜잭션 1
    participant DB as DB Server
    participant T2 as 트랜잭션 2
    T1->>DB: UPDATE A
    Note over DB: 🔒 A 락 획득
    T2->>DB: SELECT A
    Note over DB: MVCC로 즉시 읽기 (Undo Log, 대기 없음)
    DB-->>T2: 이전 버전 반환
    Note over T1,T2: ✅ 읽기가 락을 안 기다림 → 순환 고리 없음 = 데드락 없음
```

---
## 참고

* [InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html)
* [Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html)
* [Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)

