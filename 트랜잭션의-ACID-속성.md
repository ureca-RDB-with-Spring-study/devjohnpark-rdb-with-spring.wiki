## 트랜잭션의 ACID 속성

데이터베이스의 트랜잭션을 신뢰하기 위해서는 다음 속성을 만족해야한다.

* Atomicity
* Consistency
* Isolation
* Durability

ACID는 트랜잭션이 지켜야 할 네 가지 속성이고, InnoDB는 각각을 **서로 다른 메커니즘**으로 보장한다. Undo Log, Lock, MVCC로 속성을 보장할수있다.

### 원자성(Atomicity): Undo Log

원자성은 **"트랜잭션의 모든 작업이 전부 반영되거나, 전부 취소되거나" 둘 중 하나**여야 한다. 중간에 실패하면 이미 한 작업도 없던 일로 되돌려야 한다.

트랜잭션이 데이터를 쓰기 전에 그 이전 값을 Undo Log에 기록해두고, 트랜잭션이 커밋되기 전에 ROLLBACK이 일어나거나 트랜잭션이 비정상 종료되면 Undo Log를 거꾸로 적용해서 변경을 모두 취소한다. 

#### 1. 현재 레코드와 Undo log 상태

```text
[현재 상태]
현재 행, clustered index
id=1, value='D', DB_TRX_ID=300, DB_ROLL_PTR -> undo#3

undo#3
이전 버전: value='C', DB_TRX_ID=205, DB_ROLL_PTR -> undo#2

undo#2
이전 버전: value='B', DB_TRX_ID=150, DB_ROLL_PTR -> undo#1

undo#1
이전 버전: value='A', DB_TRX_ID=100, DB_ROLL_PTR -> null
```

#### 2. 쓰기시에는 현재 시점의 최신 행을 잠그고 수정하고 이전 행 위치를 저장(`DB_ROLL_PTR`)

```text
T1: UPDATE 실행
UPDATE table_name SET value = 'E' WHERE id = 1;
1. 최신 행 id=1, value='D'를 찾음
2. 해당 row에 X lock 획득
3. 변경 전 값 D를 undo log에 기록
4. clustered index의 현재 행을 E로 변경

현재 행, clustered index
id=1, value='E', DB_TRX_ID=T1, DB_ROLL_PTR -> undo#4

undo#4
이전 버전: value='D', DB_TRX_ID=300, DB_ROLL_PTR -> undo#3

undo#3
이전 버전: value='C', DB_TRX_ID=205, DB_ROLL_PTR -> undo#2

undo#2
이전 버전: value='B', DB_TRX_ID=150, DB_ROLL_PTR -> undo#1

undo#1
이전 버전: value='A', DB_TRX_ID=100, DB_ROLL_PTR -> null
```

#### 3. ROLLBACK 일어나거나 트랜잭션이 비정상 종료되면 현재 레코드가 가리키는(DB_ROLL_PTR) undo 레코드를 따라가서 현재 트랜잭션의 변경전 상태를 찾아 되돌린다. 

```text
T1 ROLLBACK
-> undo#4를 사용해서 T1의 변경 E를 취소
-> 현재 행을 이전 상태 D로 되돌림

현재 행, clustered index
id=1, value='E', DB_TRX_ID=T1, DB_ROLL_PTR -> undo#4

undo#4
이전 버전: value='D', DB_TRX_ID=300, DB_ROLL_PTR -> undo#3

undo#3
이전 버전: value='C', DB_TRX_ID=205, DB_ROLL_PTR -> undo#2

undo#2
이전 버전: value='B', DB_TRX_ID=150, DB_ROLL_PTR -> undo#1

undo#1
이전 버전: value='A', DB_TRX_ID=100, DB_ROLL_PTR -> null
```


### 일관성(Consistency): 제약 조건 + 나머지 세개의 AID 속성의 결과

일관성은 **트랜잭션 전후로 데이터베이스가 항상 유효한 상태(정의된 규칙을 만족하는 상태)를 유지**해야 한. EX) "잔고는 음수가 될 수 없다", "외래 키가 가리키는 행은 존재해야 한다".

일관성은 단일 메커니즘이 아니라 **두 축으로** 지켜진다.

- **DB가 강제하는 제약 조건**: 기본 키, 외래 키, `NOT NULL`, `CHECK`, 유니크 제약 등. 트랜잭션이 이를 위반하는 변경을 시도하면 거부된다.
- **나머지 AID 속성의 결과**: 원자성(A)이 "절반만 반영된 상태"를 막고, 격리성(I)이 "다른 트랜잭션의 중간 상태를 본 잘못된 계산"을 막고, 지속성(D)이 "커밋된 유효 상태의 유실"을 막아준다. 즉 A, I, D가 제대로 작동하면 일관성이 따라온다.

### 격리성(Isolation): MVCC + Lock

격리성은 **동시에 실행되는 여러 트랜잭션이 서로의 중간 상태에 간섭받지 않고, 마치 혼자 실행되는 것처럼** 보여야 한다.

이걸 보장하는 게 지금까지 길게 다룬 **MVCC와 Lock의 조합**이다.

- **MVCC**
	- Dirty Read 방지: 읽기에 스냅샷을 적용해, 다른 트랜잭션의 미커밋 변경을 보지 않게 한다.
	- Non-Repeatable Read 방지: 격리 수준에 따라 스냅샷 시점을 달리한다.
- **Lock**
	- 쓰기 충돌을 직렬화하고, 필요 시 베타락(`FOR UPDATE`)/공유락(`FOR SHARE`)으로 읽은 행을 보호한다. 
	- SERIALIZABLE에서는 일반 읽기(`SELECT`)까지 잠금 읽기로 바꿔 가장 강한 격리를 만든다.

격리성은 ACID 중 수준(READ UNCOMMITTED ~ SERIALIZABLE)을 조절할 수 있는 유일한 속성이다. **격리 수준을 강하게 할수록 이상 현상은 줄지만 동시성은 떨어지는 트레이드 오프가 있다.**

### 지속성(Durability): Redo Log

지속성은 **한 번 커밋된 트랜잭션은 시스템이 다운돼도 유실되지 않고 영구히 보존**돼야 한다.

이걸 보장하는 게 **Redo Log**이다. 변경이 디스크에 미처 반영되기 전이라도, 커밋 시점에 그 변경을 Redo Log에 먼저 안전하게 기록한다. 서버가 다운됐다 재시작하면 Redo Log를 다시 적용(redo)해 커밋됐지만 디스크에 못 쓴 변경을 복원한다. 

> 성능을 위해 변경된 페이지는 즉시 디스크에 쓰지 않고 버퍼 풀에 모았다가 나중에 기록(WAL, Write-Ahead Logging 방식)한다. 그래도 Redo Log에는 먼저 써두므로, 디스크 반영 전에 DB가 죽어도 커밋된 데이터는 살아남는다.

### 정리

| 속성        | 보장하는 것         | 핵심 메커니즘                        |
| --------- | -------------- | ------------------------------ |
| **A** 원자성 | 전부 반영 또는 전부 취소 | **Undo Log** (변경 전 값 기록 -> 롤백) |
| **C** 일관성 | 항상 유효한 상태 유지   | **제약 조건** + AID의 결과            |
| **I** 격리성 | 동시 트랜잭션 간 비간섭  | **MVCC + Lock**                |
| **D** 지속성 | 커밋된 데이터 영구 보존  | **Redo Log** (WAL)             |

한눈에 보면 두 로그 Undo Log과 Redo Log의 역할 분담이 ACID의 뼈대이다. **Undo Log는 "되돌리기"로 원자성을, Redo Log는 "다시 하기"로 지속성을** 책임지고, 그 위에서 **MVCC와 Lock이 격리성을** 맡으며, **일관성은 이 셋과 제약 조건이 함께 만들어내는 결과**이다.
