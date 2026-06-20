## 개요

> **현대 데이터베이스 설계의 사실상 표준**: 대리 키-PK, 자연 키-UNIQUE, 관계-비식별

| 관계 유형     | 식별 관계                           | 비식별 관계(권장)                   |
| --------- | ------------------------------- | ---------------------------- |
| **자식 PK** | 부모 PK 포함 복합키                    | 독립 대리 키(단일)                  |
| **1:N**   | PK에 의미 있으나 복합키 관리 복잡            | 단순성, 유연성, ORM 친화             |
| **1:1**   | UNIQUE 없이 1:1 강제, 유연성 낮음        | FK에 UNIQUE로 1:1 보장, 결합도 낮음   |
| **M:N**   | 복합키가 중복 규칙 강제, 확장성 심각히 낮음       | 대리 키 + FK조합 UNIQUE = 정합성+유연성 |
| **관계 변경** | PK 수정 필요 → 무결성 붕괴 위험            | FK 값/제약만 변경                  |
| **계층 확장** | PK 전파로 비대화                      | 단일 FK 하나만 추가                 |
| **ORM**   | `@IdClass`/`@EmbeddedId` 등 번거로움 | 단일 `@Id`로 자연스러움              |


---
## 1. 식별과 비식별 관계 개념

지금까지 외래 키(FK)로 테이블 간 관계를 맺어왔다. 그런데 **FK를 어떻게 쓰느냐**에 따라 관계가 두 종류로 나뉜다.

| 구분         | 부모 PK를 자식에서 어떻게 쓰는가         | 자식의 PK                   |
| ---------- | --------------------------- | ------------------------ |
| **식별 관계**  | 부모 PK를 받아 **자식 PK의 일부**로 사용 | 부모 PK를 포함한 **복합키**       |
| **비식별 관계** | 부모 PK를 받아 **일반 컬럼**으로 사용    | 자식만의 **고유한 단일 PK(대리 키)** |

두 경우 모두 부모의 키를 받아오므로 그 키는 FK가 된다. 차이는 **그 FK가 자식의 PK 일부가 되느냐**뿐이다.

- **식별 관계**: 부모의 식별자가 있어야만 자식이 자기 자신을 _식별(identify)_ 할 수 있음 → 부모와의 관계가 **신원(Identity)의 일부**가 된다.
- **비식별 관계**: 자식이 이미 자기만의 고유 식별자를 가짐 → 관계는 신원이 아니라 **단순한 연결**의 의미만 가진다.

### 강한 엔티티 / 약한 엔티티

식별 관계를 쓸지, 비식별 관계를 쓸지 결정하는 것은 비즈니스 규칙을 이해하고 데이터의 논리적 구조를 정의하는 '개념적 모델링' 단계에서 시작된다. 이는 관계의 '강도(Strength)'가 선택 기준이다.

#### 강한 엔티티(Strong Entity)

비식별 관계: 자기만의 고유 식별자로 독립 존재 가능
예: 쇼핑몰의 `member` 와 `orders` 의 관계를 보면 `member` 가 없으면 `orders`도 존재할 수 없긴 하지만, `orders`는 `order_id`로 독립 식별됨 (회원은 '누가 주문했는지'를 알려주는 정보일 뿐이라서 비식별이 합리적)

#### 약한 엔티티(Weak Entity)

식별 관계: 부모 없이는 존재 의미가 없는 자식
예: '아파트 동' 없는 '호수'


> **결론**: 식별 관계와 비식별 관계의 선택은 "이 두 데이터의 관계가 얼마나 긴밀하고 본질적인가?"라는 개념적 질문에 대한 논리 모델의 답변이라고 할 수 있다.

---
## 2. 식별 vs 비식별 - 일대다(1:N)

하나의 게시글에 여러 댓글이 달린다. ERD에서 **비식별은 점선**, **식별은 실선**으로 표시한다.

### 비식별 관계 (Non-identifying)

`comment_id` 하나로 댓글이 완벽히 식별된다. `board_id`는 단순 FK일 뿐 PK의 일부가 아니다.
```sql
CREATE TABLE board_non_identifying (
    board_id BIGINT NOT NULL AUTO_INCREMENT,
    title    VARCHAR(255) NOT NULL,
    PRIMARY KEY (board_id)
);

CREATE TABLE comment_non_identifying (
    comment_id BIGINT NOT NULL AUTO_INCREMENT,  -- 독립적인 PK(대리 키)
    board_id   BIGINT NOT NULL,                 -- 일반 컬럼 + FK
    content    TEXT   NOT NULL,
    PRIMARY KEY (comment_id),
    CONSTRAINT fk_comment_board_non FOREIGN KEY (board_id)
        REFERENCES board_non_identifying (board_id)
);
```

각 댓글이 `comment_id`(1,2,3)만으로 식별된다.

| comment_id | board_id | content       |
| ---------- | -------- | ------------- |
| 1          | 1        | 1번 글의 첫 댓글    |
| 2          | 1        | 1번 글의 두 번째 댓글 |
| 3          | 2        | 2번 글의 첫 댓글    |

#### 장점

* 단순/명확(`comment_id` 키 하나로 조회, 수정, 삭제)
* 유연(비지니스 로직이 변경되어 다른 게시글로 옮길 때 `board_id`만 `UPDATE`)
* ORM 친화적(대리 키 구조에서 가장 자연스럽고 효율적으로 동작)
 
#### 단점

* PK만 봐서는 부모와의 관계를 직관적으로 알기 어렵다(큰 단점은 아님)


### 식별 관계 (Identifying)

- PK가 `(board_id, comment_no)` **복합키**
- 일대다이므로 `board_id`만으로는 PK 구성 불가 → `comment_no` 같은 추가 정보 필요.
- 게시글당 댓글 순서에 맞춰 `comment_no`는 DB의 auto increment를 못 쓰므로 애플리케이션이 직접 번호를 만들어야한다.
```sql
CREATE TABLE comment_identifying (
    board_id   BIGINT NOT NULL,  -- PK의 일부 + FK
    comment_no BIGINT NOT NULL,  -- PK의 일부, board_id 내 순차 번호
    content    TEXT   NOT NULL,
    PRIMARY KEY (board_id, comment_no),  -- 복합 기본 키
    CONSTRAINT fk_comment_board_iden FOREIGN KEY (board_id)
        REFERENCES board_identifying (board_id)
);
```

* `comment_no`만 보면 1이 중복되지만, 복합키이므로 `(1,1) (1,2) (2,1)`은 모두 고유
* 조회 시 항상 두 키를 모두 써야 한다: `WHERE board_id = 1 AND comment_no = 2`

| board_id | comment_no | content       |
| -------- | ---------- | ------------- |
| 1        | 1          | 1번 글의 첫 댓글    |
| 1        | 2          | 1번 글의 두 번째 댓글 |
| 2        | 1          | 2번 글의 첫 댓글    |

#### 장점

* PK 자체가 의미를 가짐: `board_id=10, comment_no=3` = '10번 글의 3번째 댓글'
* 데이터 정합성 강화: 이 구조에서는 `board_id` 없이 `comment` 가 존재할 수 없다는 것이 명확하게 표현된다.
* 특정 조회 쿼리 최적화 가능: 게시글과 댓글을 항상 같이 조회하는 경우, 복합키 인덱스가 효율적으로 사용될 수 있다.
 
#### 단점

* 복합키 관리 번거로움: 조회, 수정, 삭제 시 항상 두 개의 키 값을 모두 사용해야 한다.
* 유연성 떨어짐: 부모의 PK가 자식 PK의 일부가 되므로, 댓글을 다른 게시글로 옮기는 등의 비즈니스 요구사항 변경에 대응하기 매우 어렵다.
* 확장성 떨어짐: 만약 댓글에 `reply` 라는 대댓글 기능이 추가된다면 PK 구조가 계속해서 길어지고 복잡해진다.
* ORM 매핑 복잡: ORM에서 복합키를 매핑하려면 별도의 식별자 클래스를 만드는 등 추가적인 작업이 필요하다.

---
## 3. 식별 관계의 문제점

### 1. 유연성 부족:  관계 변경의 어려움

상황: "1번 게시글의 2번 댓글을 2번 게시글로 옮겨라."

**비식별 관계**라면 FK 값만 변경히면, 댓글의 정체성(`comment_id=2`)은 유지한 채 소속만 깔끔히 변경된다. 이것이 **느슨한 결합(Loosely Coupled)** 의 유연성이다.

```sql
UPDATE comment_non_identifying
SET board_id = 2
WHERE comment_id = 2;
```

**식별 관계**라면 `board_id`는 PK의 일부다. 이를 바꾸는 것은 **PK 자체를 수정**하는 것. PK는 불변성(Immutability)을 가정하는 것이 현대 설계의 기본 원칙이다. 다른 테이블이 이 복합키를 참조 중이었다면 **데이터 무결성 붕괴**가 발생한다.

### 2. PK 컬럼의 전파(PK 오염): 손자 테이블 추가 시

#### 식별 관계

```sql
-- 손자: 부모의 복합키 (board_id, comment_no)를 모두 상속
CREATE TABLE reply_identifying (
    board_id   BIGINT NOT NULL,  -- 조상 PK 상속 (PK + FK)
    comment_no BIGINT NOT NULL,  -- 부모 PK 상속 (PK + FK)
    reply_no   BIGINT NOT NULL,  -- 고유 번호
    content    TEXT   NOT NULL,
    PRIMARY KEY (board_id, comment_no, reply_no),  -- 3개짜리 복합키!
    CONSTRAINT fk_reply_to_comment FOREIGN KEY (board_id, comment_no)
        REFERENCES comment_identifying (board_id, comment_no)
);
```

게시글 → 댓글 → 대댓글(reply) 계층을 **식별 관계**로 설계하면 다음 문제가 발생한다.

- **PK의 비대화**: 3단계인데 벌써 PK가 3컬럼. 깊어질수록 계속 길어진다.
- **복잡한 SQL**: `WHERE board_id=1 AND comment_no=10 AND reply_no=3`
- **어려운 JOIN**: 조인 조건에 3컬럼을 모두 명시해야 함.
- **ORM 복잡**: `@EmbeddedId`, `@IdClass` 등 번거로운 추가 작업 필요.

#### 비식별 관계

**비식별 관계**였다면 모든 테이블이 단순 단일 PK를 가졌을 것이다: 위의 문제가 발생하지 않는다.

```sql
CREATE TABLE reply_non_identifying (
    reply_id   BIGINT NOT NULL AUTO_INCREMENT,  -- 독립적인 PK
    comment_id BIGINT NOT NULL,                 -- 부모 참조 FK 하나뿐
    content    TEXT   NOT NULL,
    PRIMARY KEY (reply_id),
    CONSTRAINT fk_reply_comment_non FOREIGN KEY (comment_id)
        REFERENCES comment_non_identifying (comment_id)
);
```

---
## 4. 식별 vs 비식별 SQL 쿼리, 성능 측면 비교

### 단순 조회

* **비식별 조회**: 댓글의 고유 ID 하나만 알면 되므로 매우 단순하고 직관적
* **식별 조회**: 댓글을 찾기 위해 부모 ID와 자식 번호를 모두 알아야 한다. 애플리케이션에서 관리해야 할 값이 더 많아진다.

```sql
-- 비식별: 고유 ID 하나만 알면 됨
SELECT content FROM comment_non_identifying WHERE comment_id = 500;

-- 식별: 부모 ID + 자식 번호를 모두 알아야 함
SELECT content FROM comment_identifying WHERE board_id = 10 AND comment_no = 3;
```

### 조인과 조회

식별 관계는 손자 테이블(`reply`)을 조회할 때 조인 없이 데이터를 찾을 수 있다.

요구: "`board_id`가 1인 모든 대댓글을 찾아라." 

- **비식별**: `reply`에 `board_id`가 없어 **조인 필요** (단, 조인용 인덱스가 작고 단순)
- **식별**: `reply`에 `board_id`가 있어 **조인 없이** 빠르게 조회 가능 (단, 크고 무거운 복합 인덱스)

### 단일 식별자가 주는 강력함

> 단일 식별자를 사용하는 비식별 관계는 데이터베이스뿐만 아니라, 그 데이터를 사용하는 **애플리케이션의 모든 계층(API, 비즈니스 로직, 데이터 접근 등)을 더 단순하고 견고하게 만들어주는 핵심적인 설계 원칙**이다.

#### 1. API/URL 설계의 단순성

- 비식별: `/comments/500` → 명확하고 직관적
- 식별: `/boards/10/comments/3` → 부모까지 경로에 포함되어 길고 복잡, 댓글이 독립 자원이 아니라 종속 형태가 됨

#### 2. 개발 편의성 / 실수 방지

* 비식별: `deleteComment(commentId)` 처럼 파라미터 하나만 받으면 되므로 함수를 만들고 사용 하기가 매우 쉽다.
* 식벌: `deleteComment(boardId, commentNo)` 처럼 두 개의 파라미터를 받아야 한다. 개발자가 가 실수로 두 값의 순서를 바꾸어 넣는 버그가 발생할 수도 있고, 데이터를 전달하는 과정 전체가 더 번거로워진다.

#### 3. ORM과의 조화 (Java/JPA 예시)

* 비식별: `Comment` 라는 객체는 `id` 라는 하나의 필드로 명확하게 식별된다. 이는 객체지향의 원칙과도 잘 맞으며, ORM 프레임워크가 가장 자연스럽고 효율적으로 처리할 수 있는 구조다.
* 식별: ORM에서 복합키를 다루려면 별도의 식별자 클래스(`CommentId` )를 만드는 등 훨씬 복잡하고 번거로운 추가 작업이 필요하다. 이는 코드의 양을 늘리고 유지보수를 어렵게 만든다. (식별자가 2개가 아니라 3~4개로 늘어나면 이 복잡성은 더욱 커진다.)


### 인덱스 전략

> **성능 관점 결론**: 식별 관계가 특정 시나리오에서 인덱스 없이 빠를 수 있다. 하지만 비식별에서 FK 인덱스 하나 추가하는 것은 전혀 어렵지 않은 일반적인 최적화다. **인덱스 하나 추가로 식별 관계의 단점(복잡성·경직성)을 피하면서 비식별의 장점을 모두 누릴 수 있다.** 사소한 인덱스 이점을 위해 설계 전체의 유연성을 희생하는 것은 현명하지 않다.

데이터베이스 성능은 인덱스를 얼마나 잘 활용하느냐에 달려있다. 두 관계는 인덱스 구조와 활용 방식에서 미묘하지만 중요한 차이를 보인다.

요구: "10번 게시글의 모든 댓글을 조회하라."

#### 비식별 관계에서의 인덱스 전략

PK는 `comment_id`라서 `WHERE board_id = 10`을 빠르게 하려면 FK인 `board_id` 컬럼에 인덱스를 따로 만들어야 한다. 해당 인덱스가 없다면 DB는 `comment_non_identifying` 테이블 전체를 스캔(Full Table Scan)해야 하므로 댓글이 많아질수록 성능이 급격히 저하된다. 

> MySQL의 경우 FK 제약조건을 설명하면 자동으로 인덱스를 생성한다. 만약 외래 키 제약조건을 사용하지 않는다면 반드시 인덱스를 생성해야 한다.

#### 식별 관계에서의 인덱스 전략

복합 PK `(board_id, comment_no)`의 **첫 번째 컬럼**이 `board_id`이므로 별도 인덱스 없이도 빠르다.

---
## 5. 식별 vs 비식별 관계 - 일대일(1:1)

> **결론**: 특별한 경우가 아니면 1:1도 **비식별 관계 권장**되며, 식별 관계는 '논리적으로 완전히 하나의 테이블로 취급'해야 할 때(예: 컬럼이 너무 많아 자주 쓰는/거의 안 쓰는 그룹으로 분리하는 성능 최적화)만 제한적으로만 고려

회원(`MEMBER` )과 회원 상세정보(`MEMBER_DETAIL` )의 1:!관계를 예로 들어보자.

### 비식별 관계 - UNIQUE로 1:1 보장

```sql
CREATE TABLE member_detail_non_identifying (
    member_detail_id BIGINT NOT NULL AUTO_INCREMENT,  -- 독립적인 PK
    member_id        BIGINT NOT NULL,                 -- 일반 컬럼 + FK + UNIQUE
    bio              TEXT   NULL,
    PRIMARY KEY (member_detail_id),
    UNIQUE KEY uq_member_id (member_id),              -- 1:1 보장용 UNIQUE
    CONSTRAINT fk_detail_member_non FOREIGN KEY (member_id)
        REFERENCES member_non_identifying (member_id)
);
```

상세 정보가 없는 회원까지 함께 보려면 `LEFT JOIN` 수행

```sql
SELECT m.member_id, m.name, md.bio
FROM member_non_identifying m
LEFT JOIN member_detail_non_identifying md ON m.member_id = md.member_id;
```

### 식별 관계 - 부모 PK를 PK이자 FK로

`member_id` 하나가 PK이자 FKPK는 본질적으로 UNIQUE + NOT NULL이므로 **UNIQUE 제약 없이도 완벽한 1:1**을 보장한다.
```sql
CREATE TABLE member_detail_identifying (
    member_id BIGINT NOT NULL,  -- PK + FK 동시 수행
    bio       TEXT   NULL,
    PRIMARY KEY (member_id),
    CONSTRAINT fk_detail_member_iden FOREIGN KEY (member_id)
        REFERENCES member_identifying (member_id)
);
```

### 장단점

- **비식별**: 결합도 낮음(독립성·유연성), 전체 스키마 일관성. 단점은 1:1 보장용 UNIQUE가 추가로 필요한 것.
- **식별**: 두 테이블이 논리적으로 하나의 개념임을 구조로 표현, UNIQUE 불필요로 단순. 단점은 유연성 낮음.

### 1:1 → 1:N 변경 시 

만일, 요구사항이 회원이 멀티 프로필(자기소개)을 가질 수 있도록 변경한다면 아래의 차이가 발생한다.

- **비식별**: `member_id`의 UNIQUE 제약 **하나만 삭제**하면 끝 (PK 구조는 그대로)
- **식별**: 1:1을 강제하는 것이 PK(`member_id`) 그 자체이므로 PK를 바꿔야 함 → 새 PK 추가, 기존 PK 제약 삭제, 새 PK 지정, FK 재정의… 사실상 비식별 모델로 전환하는 대공사. 이 테이블을 참조하는 모든 코드 수정 위험

---

## 6. 식별 vs 비식별 관계 - 다대다(M:N)

> **결론**: 다대다(M:N) 관계를 해결하는 연결 테이블은 **비식별 관계**로 설계하는 것이 훨씬 더 유연하고 확장성이 높다.

* 예시: 주문(orders)과 상품(product)의 연결테이블(order_item)
* 비즈니스 규칙: "하나의 주문에 동일 상품이 중복 기록되면 안 된다." 
* 비즈니스 규칙 예시: 주문 100번에 청바지(`product_id`)가 두 번 들어가면 안 됨

### 식별 관계: 복합키가 규칙을 강제

> **식별 관계의 가장 큰 특징은 PK 자체가 비지니스 규칙을 강제**: PK에 포함되는 컬럼의 조합이 테이블 전체에서 유일해야 함

```sql
CREATE TABLE order_item_identifying (
    order_id       BIGINT NOT NULL,  -- PK의 일부 + FK
    product_id     BIGINT NOT NULL,  -- PK의 일부 + FK
    order_price    INT    NOT NULL,
    order_quantity INT    NOT NULL,
    PRIMARY KEY (order_id, product_id),  -- 복합 PK = 중복 자동 차단
    CONSTRAINT fk_oi_iden_orders  FOREIGN KEY (order_id)   REFERENCES orders_identifying (order_id),
    CONSTRAINT fk_oi_iden_product FOREIGN KEY (product_id) REFERENCES product_identifying (product_id)
);
```

중복 입력 시도 → DB가 거부

```
Error Code: 1062. Duplicate entry '100-1' for key 'order_item_identifying.PRIMARY'
```

#### 장점

* **비니지스 규칙 강제**: 복합 키(PK) 자체가 중복을 막아주므로 데이터 정합성을 확실히 보장한
* **복합키 인덱스 효율**: `order_id` 와 `product_id` 를 함께 조회하는 쿼리에서 복합키 인덱스가 효율적으로 동작할 수 있다.

#### 단점

* **유연성 부족**: 만약 '하나의 주문에 옵션이 다른 동일 상품을 여러 개 담을 수 있다'는 요구사항이 생기면 이 모델은 즉시 한계에 부딪힌다. PK에 `option_id` 같은 컬럼을 또 추가해야만 한다. PK는 불변해야 한다. 이것은 PK를 바꾸는 매우 심각한 변경이다.
* **복잡성 증가**: 복합키는 관리 및 사용이 불편하고, ORM 매핑도 더 복잡해진다.

### 비식별 관계: 대리 키 + UNIQUE (실무 권장)

* 비즈니스 규칙: '하나의 주문에는 동일한 상품이 중복으로 들어가면 안 된다'
* 이유: '주문번호 100번'에 '청바지' 상품이 두 번 기록되면 안 된다. 데이터가 중복으로 쌓이면 나중에 통계를 낼 때나 재고를 계산할 때 심각한 오류를 유발할 수 있다.

연결 테이블이 자신만의 고유한 PK를 가진다. 대리 키만 쓰면 `(order_id, product_id)` 중복이 막히지 않는다. 그래서 **UNIQUE 제약**을 추가한다

```sql
CREATE TABLE order_item_non_identifying (
    order_item_id  BIGINT NOT NULL AUTO_INCREMENT,  -- 독립적인 PK(대리 키)
    order_id       BIGINT NOT NULL,                 -- 일반 컬럼 + FK
    product_id     BIGINT NOT NULL,                 -- 일반 컬럼 + FK
    order_price    INT    NOT NULL,
    order_quantity INT    NOT NULL,
    PRIMARY KEY (order_item_id),
    UNIQUE KEY uq_order_item (order_id, product_id),  -- 핵심: 조합 중복 방지
    CONSTRAINT fk_oi_non_orders  FOREIGN KEY (order_id)   REFERENCES orders_non_identifying (order_id),
    CONSTRAINT fk_oi_non_product FOREIGN KEY (product_id) REFERENCES product_non_identifying (product_id)
);
```

중복 입력 시도 → DB가 거부 (PK가 아닌 UNIQUE 위반)

```
-- 100번 주문에 1번 상품(청바지) 추가
INSERT INTO order_item_non_identifying(order_id, product_id, order_price, order_quantity)  VALUES (100, 1, 30000, 1);

-- 실수로 동일한 상품을 한 번 더 추가
INSERT INTO order_item_non_identifying(order_id, product_id, order_price, order_quantity) VALUES (100, 1, 30000, 1);

Error Code: 1062. Duplicate entry '100-1' for key 'order_item_non_identifying.uq_order_item'
```

#### 장점: 실무 권장 이유 (M:N 관계 모델링 방식)

* 비식별 관계의 장점인 단순하고 유연한 구조는 그대로 유지
* 식별 관계의 장점인 데이터 정합성도 보장(중복 방지)까지 `UNIQUE` 제약조건을 통해 가능
* ORM 친화적으로 `OrderItem` 이라는 엔티티를 다른 엔티티들과 동일한 방식으로 단순하게 다룸

### 식별 관계 vs 비식별 관계에서의 확장성 비교

* **새로운 요구사항**: "고객이 장바구니에 같은 티셔츠를 담더라도, 'L 사이즈, 흰색'과 'M 사이즈, 검은색'처럼 옵션이 다르면 별개의 상품으로 주문할 수 있게 해라."
* **새로운 비지니스 규칙 적용**: 중복 기준이 `(order_id, product_id)` → `(order_id, product_id, option_id)`로 바뀌어야 한다.

#### 비식별: 유연한 확장 (PK 수정 X)

> 테이블의 PK이자 정체성인 (`order_item_id`)은 그대로 유지하며, 비지니스 규칙을 담당하는 `UNIQUE`만 교체할 수 있다. 옵션만 다른 동일 상품을 여러 건 담을 수 있다.

비식별 관계일때 변경 작업시 RDB 통합 SQL
```sql
-- 1. 새로운 컬럼 추가 (상품에 옵션이 없는 경우도 있으므로 NULL 허용)
ALTER TABLE order_item_non_identifying
ADD COLUMN option_id BIGINT NULL;

-- 2. 기존 UNIQUE 제약조건(order_id, product_id) 삭제
ALTER TABLE order_item_non_identifying
DROP KEY uq_order_item;

-- 3. 새로운 UNIQUE 제약조건 추가
ALTER TABLE order_item_non_identifying
ADD UNIQUE KEY uq_order_item_option (order_id, product_id, option_id);
```

> MySQL은 NULL을 서**로 다른 값으로 취급** → (동일 주문, 상품, NULL) 조합은 중복 허용될 수 있으니 주의

**MySQL**은 **인덱스 변경 전 FK를 먼저 DROP했다가 작업 후 다시 추**가해야 하는 경우가 있다. 
```sql
-- 외래 키(Foreign Key) 제약조건 삭제 (MySQL에서는 인덱스 변경 전 FK를 먼저 삭제해야 한다)
ALTER TABLE order_item_non_identifying DROP FOREIGN KEY fk_oi_non_orders;
ALTER TABLE order_item_non_identifying DROP FOREIGN KEY fk_oi_non_product;

-- 1. 새로운 컬럼 추가 (상품에 옵션이 없는 경우도 있으므로 NULL 허용)
ALTER TABLE order_item_non_identifying
ADD COLUMN option_id BIGINT NULL;

-- 2. 기존 UNIQUE 제약조건 삭제
ALTER TABLE order_item_non_identifying DROP INDEX uq_order_item;

-- 3. 새로운 UNIQUE 제약조건 추가, option_id 추가
ALTER TABLE order_item_non_identifying
ADD UNIQUE KEY uq_order_item_option (order_id, product_id, option_id);

-- 외래 키 제약조건 다시 추가
ALTER TABLE order_item_non_identifying ADD CONSTRAINT fk_oi_non_orders
FOREIGN KEY (order_id) REFERENCES orders_non_identifying(order_id);
ALTER TABLE order_item_non_identifying ADD CONSTRAINT fk_oi_non_product

FOREIGN KEY (product_id) REFERENCES product_non_identifying(product_id);
```

> **대리 키 + 비식별 관계**: 현대 애플리케이션 개발에서는 '**기본적으로 모든 관계는 비식별 관계로 설계**'하고, '**PK는 비즈니스와 무관한 대리 키를 사용한다**'는 원칙을 따르는 것이 현명한 선택이다. 이것이 변화에 유연하게 대처하고 유지보수하기 좋은 시스템을 만드는 현대적인 설계 방법이다.

#### 식별: 깨지기 쉬운 구조 (PK 수정 O)

식별 관계에선 `(order_id, product_id)` 자체가 PK라서 새 요구가 PK를 정면 위반한다. 이는 `option_id`를 포함한 3컬럼 복합 PK로 **PK 자체를 변경**해야 함 → 운영 중 매우 위험, 이 복합키를 참조하던 곳까지 여파가 있다.

---
## 7. 현대적 설계 트렌드

### 과거에 식별 관계가 선호된 이유

- **논리적 명확성**: '부모 없이 자식 없다'를 구조로 직접 표현
- **저장 공간 절약**: 저장 공간이 비싸던 시절, 별도 ID 컬럼을 낭비로 여김
- **쿼리 최적화**: 특정 시나리오에서 PK 인덱스를 바로 활용

하지만 소프트웨어 복잡성이 폭증하고 변화 속도가 빨라진 현대에는 이 장점들이 대부분 퇴색

### 현재 비식별 관계가 대세인 이유

1. **유연성과 확장성**: 느슨한 결합 → PK 변경 없이 관계, 규칙 수정
2. **단순성과 일관성**: 모든 테이블이 `id` 단일 대리 키 → 구조 예측, JOIN, 로직 작성 쉬움
3. **ORM 친화성**: JPA/Hibernate, Django ORM 등은 단일 식별자를 기본 전제로 설계됨
4. **비즈니스 로직과의 분리**: 비즈니스 값(주민번호 등)을 신원(PK)과 묶지 않아, 외부 규칙 변화로부터 구조를 보호하는 '방화벽' 역할

### 데이터베이스 설계의 황금률

1. **기본 키(PK)**: 비즈니스와 무관한 대리 키(Surrogate Key) 사용하며 `BIGINT AUTO_INCREMENT`가 일반적
2. **관계**: 모든 관계는 비식별 관계로 설계 (부모 PK는 자식의 일반 컬럼 FK으로 참조)
3. **비지니스 규칙**: 중복 방지 등 비즈니스 규칙은 PK로 해결하려 하지 않고 UNIQUE 제약으로 보장 

이 세 원칙은 **신원(Identity), 관계(Relationship), 규칙(Rule)** 을 명확히 분리해, 각각의 변경이 서로에 미치는 영향을 최소화한다.

### 예외: 식별 관계를 고려해볼 수 있는 경우 (모두 만족 시)

- 자식이 부모 존재에 완벽히 종속(진정한 Weak Entity)
- 자식이 독립적으로 조회될 일이 절대 없고 항상 부모를 통해서만 접근
- 향후 이 관계가 바뀔 가능성이 전혀 없다고 확신

예를 들어, 시스템의 모든 로그를 기록하는 `LOG` 테이블과, 그 로그의 매우 상세한 내부 데이터를 저장하는 `LOG_DETAIL` 테이블이 있다고 가정해 보자. `LOG_DETAIL` 은 `LOG` 없이는 아무 의미가 없으며, 절대 단독으로 사용되지 않을 수 있다. 이런 제한적인 경우에 한해 식별 관계를 적용할 수도 있다.

하지만 이 경우에도, 시스템 전체의 설계 일관성을 위해 비식별 관계로 설계하는 것이 장기적으로는 더 나은 선택일 수 있다.


