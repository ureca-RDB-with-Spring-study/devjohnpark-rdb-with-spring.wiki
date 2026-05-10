## 비지니스 규칙과 제약사항

### 1. 고객 가입

1. 모든 고객은 고유 이메일 주소를 가져야한다.
2. 이름과 이메일은 필수 정보이다.

```mysql
CREATE TABLE IF NOT EXISTS users (  
    user_id BIGINT AUTO_INCREMENT PRIMARY KEY,  
    name        VARCHAR(255)  NOT NULL,  
    email       VARCHAR(255) NOT NULL UNIQUE,  
    password    VARCHAR(255) NOT NULL,  
    address     VARCHAR(500),  
    birth_date  DATE,  
    create_at   DATETIME DEFAULT CURRENT_TIMESTAMP  
);
```

### 2. 주문 생성

1. 주문은 반드시 특정 고객과 특정 상품에 연결되어야한다.
2. 하나의 주문에 한 종류의 상품만 선택할수있다.
3. 상품의 수량은 선택할수있다.

```mysql
CREATE TABLE orders (  
    order_id    INT AUTO_INCREMENT PRIMARY KEY,  
    customer_id INT NOT NULL,  
    product_id  INT NOT NULL,  
    quantity    INT NOT NULL,  
    order_date  DATETIME DEFAULT CURRENT_TIMESTAMP, 
    CONSTRAINT fk_orders_customers FOREIGN KEY (customer_id) REFERENCES customers (customer_id),  
    CONSTRAINT fk_orders_products  FOREIGN KEY (product_id)  REFERENCES products  (product_id)  
);
```

### 3.  주문 상태 관리

주문이 생성되면 기본 상태는 'PENDING'이며, 이후 'SHIPPED', 'COMPLETED', 'CANCELLED'으로 변경될수있다.

* PENDING: 대기
* SHIPPED: 배송
* COMPLETED: 완료
* CANCELLED: 취소

```mysql
CREATE TABLE orders (  
    order_id    INT AUTO_INCREMENT PRIMARY KEY,  
    customer_id INT NOT NULL,  
    product_id  INT NOT NULL,  
    quantity    INT NOT NULL,  
    order_date  DATETIME DEFAULT CURRENT_TIMESTAMP,  
    status      VARCHAR(20) NOT NULL DEFAULT 'PENDING',  
    CONSTRAINT fk_orders_customers FOREIGN KEY (customer_id) REFERENCES customers (customer_id),  
    CONSTRAINT fk_orders_products  FOREIGN KEY (product_id)  REFERENCES products  (product_id)  
);
```


### 4. 재고 관리

주문이 발생하면 해당 상품 테이블의 재고는 주문한 만큼 차감되어야한다. 
```mysql
CREATE TABLE IF NOT EXISTS products (  
    product_id     BIGINT AUTO_INCREMENT PRIMARY KEY,  
    name           VARCHAR(255) NOT NULL,  
    category       VARCHAR(100),  
    description    TEXT,  
    price          INT NOT NULL,  
    stock_quantity INT NOT NULL DEFAULT 0  
);
```

이 로직은 데이터베이스가 아니라 애플리케이션에서 구현해야한다. (?)

#### 질의: 데이터베이스에서도 구현이 가능한데 왜 애플리케이션에서 구현해야할까?

아래의 방식으로 데이터베이스에서 상품 테이블의 재고를 주문한 만큼 처리되도록 구현이 가능하다.
```mysql
BEGIN;  -- 트랜잭션 시작
다른 요청이 끼어들지 못하게)
-- 1. 재고 확인 + 락 (FOR UPDATE): 해당 행을 트랜잭션이 끝날때까지 잠금
-- 다른 트랜잭션이 이 행을 수정하거나 FOR UPDATE로 읽으려 하면 대기
-- FOR UPDATE: "업데이트를 하기 위해 (ROW에 LOCK을 걸다.)"
SELECT stock_quantity FROM products WHERE id = 1 FOR UPDATE;

-- 2. 주문 생성
INSERT INTO orders (user_id, product_id, quantity) VALUES (1, 1, 3);

-- 3. 재고 차감
UPDATE products SET stock_quantity = stock_quantity - 3 WHERE id = 1 AND stock_quantity >= 3;

COMMIT;  -- 모두 성공 시 반영
-- 중간에 실패하면 ROLLBACK해서 아무것도 반영 안되게한다.
```

**동시에 두 주문이 들어오는 상황**

* 락을 사용하지 않을시 레이스 컨디션 발생 (둘 이상의 스레드가 공유자원에 접근해서 조작할때 타이밍에 따라 경쟁 조건이 생겨서 예상치 못한 결과 발생)
	1. 주문 A: SELECT stock_quantity → 재고 10개 확인
	2. 주문 B: SELECT stock_quantity → 재고 10개 확인  (A가 아직 차감 안 함)
	3. 주문 A: UPDATE stock_quantity = 10 - 5 → 5개
	4. 주문 B: UPDATE stock_quantity = 10 - 8 → 2개  (실제론 재고 없는데 통과됨)

* 락이 걸린 후 동작
	1. 주문 A: SELECT ... FOR UPDATE → 락 획득
	2. 주문 B: SELECT ... FOR UPDATE → 대기 중
	3. 주문 A: 재고 확인 → 차감 → COMMIT → 락 해제
	4. 주문 B: 대기 끝 → 락 획득 → 재고 재확인 → 차감

#### 대답: 애플리케이션 로직 구현 + DB 제약 조건으로 이중 보호


**애플리케이션: 로직 구현**
- 비즈니스 절차 (재고 부족 시 어떤 예외 -> 응답을 던질지 등)
- 트랜잭션 범위를 명확히 제어
- 테스트 작성이 용이
- 복잡한 조건 처리 (쿠폰 적용, 예약 재고 등)

```java
// 예시: 주문 생성 시 재고 차감
public void createOrder(int userId, int productId, int quantity) throws SQLException {
    Connection conn = dataSource.getConnection();

    try {
        conn.setAutoCommit(false); // 트랜잭션 시작

        // 1. 재고 확인 (비관적 락)
        int stock = 0;
        String selectSql = "SELECT stock_quantity FROM products WHERE id = ? FOR UPDATE";
        try (PreparedStatement ps = conn.prepareStatement(selectSql)) {
            ps.setInt(1, productId);
            ResultSet rs = ps.executeQuery();
            if (rs.next()) {
                stock = rs.getInt("stock_quantity");
            }
        }

        if (stock < quantity) {
            throw new IllegalStateException("재고 부족");
        }

        // 2. 주문 생성
        String insertSql = "INSERT INTO orders (user_id, product_id, quantity) VALUES (?, ?, ?)";
        try (PreparedStatement ps = conn.prepareStatement(insertSql)) {
            ps.setInt(1, userId);
            ps.setInt(2, productId);
            ps.setInt(3, quantity);
            ps.executeUpdate();
        }

        // 3. 재고 차감
        String updateSql = "UPDATE products SET stock_quantity = stock_quantity - ? WHERE id = ?";
        try (PreparedStatement ps = conn.prepareStatement(updateSql)) {
            ps.setInt(1, quantity);
            ps.setInt(2, productId);
            ps.executeUpdate();
        }

        conn.commit(); // 모두 성공 시 반영

    } catch (Exception e) {
        conn.rollback(); // 실패 시 롤백
        throw e;
    } finally {
        conn.setAutoCommit(true);
        conn.close();
    }
}
```

**DB 제약 이중 보호: 안정망**

- 애플리케이션 버그나 직접 DB 쿼리 실행 시 데이터 정합성 보장
- 최후의 방어선 역할

```mysql
-- CHECK 제약: 재고가 절대 음수가 되지 않도록 
ALTER TABLE products ADD CONSTRAINT chk_stock_non_negative CHECK (stock_quantity >= 0);
```

애초에 상품 테이블 설계가 아래처럼 되어야한다.
```mysql
CREATE TABLE IF NOT EXISTS products (
    product_id     BIGINT AUTO_INCREMENT PRIMARY KEY,
    name           VARCHAR(255) NOT NULL,
    category       VARCHAR(100),
    description    TEXT,
    price          INT NOT NULL,
    stock_quantity INT NOT NULL DEFAULT 0,
    CONSTRAINT chk_stock_non_negative CHECK (stock_quantity >= 0)  -- CHECK 제약: 재고가 절대 음수가 되지 않도록 제약 조건 설정
);
```

#### 요약

**정합성이 중요한 로직**은 애플리케이션과 데이테베이스를 함께 사용해서 해결한다.

1. 애플리케이션: 주문 요청(재고 확인 + 트랜잭션 + 비즈니스 로직)
2. 데이터베이스: 정합성 보장(CHECK 제약으로 음수 재고 원천 차단)


### 직원 관리 구조

* 직원은 매니저를 가질 수 있다.
* 매니저 또한 직원이다. 
* 매니저가 없는 최상위 직원이 존재할 수 있다.

```mysql
CREATE TABLE IF NOT EXISTS employees (  
      employee_id  BIGINT AUTO_INCREMENT PRIMARY KEY,  
      name         VARCHAR(255) NOT NULL,  
      manager_id    BIGINT NULL, -- 관리자는 NULL 값을 가질수있음  
      CONSTRAINT fk_employees_manager FOREIGN KEY (manager_id) REFERENCES employees (employee_id) -- SELF JOIN  
);
```


### 상품 사이즈, 색상 옵션 조합 테이블 (CROSS JOIN 실습용)

상품의 다양한 옵션을 조합하기 위한 기준 데이터를 정의한다. 

* size: 상품의 사이즈 옵션 (e.g., 'S', 'M', 'L', 'XL')
* color: 상품의 색상 옵션 (e.g., 'Red', 'Blue', 'Black')

```mysql
-- 사이즈 테이블
CREATE TABLE sizes (
	size VARCHAR(10) PRIMARY KEY
);

-- 색상 테이블 
CREATE TABLE colors (
	color VARCHAR(20) PRIMARY KEY
);
```

`
## 테이블 관계

### 고객 주문 상품의 관계

* 고객(`customers`)은 여러 개의 주문(`orders`)을 생성할수있다.
* 상품(`products`)은 여러 주문(`orders`)에 포함될수있다.
* 하나의 주문은 한명의 고객과 하나의 상품에 연결된다.

### 기타 관계

* 직원(`employees`)은 다른 직원을 관리하는 계층 구조(SELF JOIN)를 가진다.
* `manager_id`를 통해 상사를 알수 있다.
* 사이즈(`sizes`)와 색상(`colors`) 테이블은 상품의 모든 옵션 조합을 생성하기 위해 사용된다.

---
## 조인(Join)의 필요성

### 요구사항 

"최근 주문 현황을 고객 이름과 상품명을 포함해서 보고서 추출"하는 요구사항을 받았다. 그런데`orders` 테이블에는 고객 이름과 상품명이 없다. 이 테이블만 보고서는 `user_id` 가 1인 고객이 누구인지, `product_id` 가 4인 상품이 무엇인지 바로 알 수가 없다.

결국 다음과 같은 추가 과정이 필요하다.
* 고객 이름을 구하기 위해서는 `users` 테이블을 통해 `user_id` 에 해당하는 고객명을 하나하나 직접 찾아야 한다.
* 상품명을 구하기 위해서는 `products` 테이블을 통해 `product_id` 에 해당하는 상품명을 하나하나 직접 찾아야 한다.

데이터가 많이 없다면 고객명과 상품명을 각 테이블에서 직접 찾아서 보고서를 작성해도 되겠지만, 데이터가 수백만 건이라면 상당히 큰 어려움이 있다.

### 질의

여러 테이블에 나누어 저장하지 말고 처음부터 하나의 큰 테이블에 주문 정보, 고객 정보, 상품 정보를 모두 저장하면 좋을까?

#### 대답

만약 모든 데이터를 하나의 테이블에 저장한다면?

| order_id | order_date | user_name | user_email | product_name  |  price | quantity |
| -------: | ---------- | --------- | ---------- | ------------- | -----: | -------: |
|        1 | 2025-06-10 | 션         | sean@...   | 프리미엄 게이밍 마우스  |  75000 |        1 |
|        2 | 2025-06-10 | 션         | sean@...   | 관계형 데이터베이스 입문 |  28000 |        2 |
|        3 | 2025-06-11 | 네이트       | nate@...   | 기계식 키보드       | 120000 |        1 |
|      ... | ...        | ...       | ...        | ...           |    ... |      ... |

1. **데이터 중복 (Redundancy)**: 션' 고객이 상품을 100번 주문했다고 생각해 보자. 그의 이름, 이메일, 주소 정보가 100번이나 불필요하게 반복 저장된다. 이건 매우 큰 저장 공간의 낭비다.
2. **갱신 이상 (Update Anomaly)**: 만약 '션' 고객이 이메일 주소를 변경했다고 가정해 보자. 우리는 '션'이 주문한 100개의 주문 데이터를 모두 찾아서 이메일 정보를 일일이 새로운 주소로 변경해야 한다. 게다가 어떤 주문에서는 고객의 이메일이 예전 주소로, 다른 주문에서는 새 주소로 저장되어 데이터의 일관성이 깨져버린다.
3. **삽입 이상 (Insertion Anomaly)**: 우리 쇼핑몰에 아직 아무도 주문하지 않은 새로운 상품 '초경량 노트북'을 등록하고 싶다. 하지만 이 테이블 구조에 '주문'이 발생해야만 데이터를 추가할 수 있다. 주문한 사람이 없으니, 상품 정보조차 등록할 수 없는 말도 안되는 상황이 발생한다.
4. **삭제 이상 (Deletion Anomaly)**: '이순신' 고객이 딱 한 번 주문한 기록이 있다고 하자. 만약 회사 정책상 이 주문 기록을 삭제해야 한다면 어떻게 될까? 주문 데이터를 삭제하는 순간, '이순신' 고객의 이름, 이메일, 주소 정보까지 데이터베이스에서 영원히 사라져버릴 수 있다. 우리는 단지 주문 내역 하나를 지웠을 뿐인데, 소중한 고객 정보까지 잃게 되는 것이다.

### 결론

이러한 문제들 때문에 우리는 **데이터베이스를 설계**할 때 **정규화(Normalization)**라는 과정을 거친다. 정규화는 **데이터의 중복을 최소화**하고, **데이터의 일관성을 해치는 '이상 현상'들을 방지**하기 위해 데이터를 논리적인 단위로 분리하는 과정이다. 우리가 `users` , `products` , `orders`로 테이블을 나눈 것이 바로 이 정규화의 결과물이다.

그래서 잘 관리하기 위해 분리시킨 데이터에서 의미 있는 정보를 얻으려면, 이 흩어진 데이터를 다시 통합해야한다. "어떤 고객이 어떤 상품을 주문했는지"와 같은 통합된 보고서를 만들기 위해, 분리된 테이블들을 다시 연결해야 하는 것이다. 이때 사용하는 기술이 조인(`JOIN`)이다.

조인은 두 개 이상의 테이블을 특정 컬럼을 기준으로 연결해서 하나의 테이블인것처럼 제공하는 기능이다. 보통 테이블을 설계할 때 연결고리로 사용하는 기본 키(Primary Key) 와 외래 키(Foreign Key)를 사용해 이들을 합친다.

* `orders` 테이블의 `user_id` 외래 키(FK)는 `users` 테이블의 `user_id` 기본 키(PK)와 연결된다.
* `orders` 테이블의 `product_id` 외래 키(FK)는 `products` 테이블의 `product_id` 기본 키(PK)와 연결된다.

조인은 정규화(데이터 분리)를 통해 얻는 데이터의 **일관성**과 **효율성**을 확보하고 필요할때 데이터 통합을 하게해준다. 조인은 크게 내부 조인(`INNER JOIN` )과 외부 조인(`OUTER JOIN` )으로 나눌 수 있다. 

---
## 내부 조인(INNER JOIN)

**예제**: "주문이 완료된(`COMPLETED` ) 모든 주문에 대해, 어떤 고객이 주문했는지 고객 ID, 고객 이름과 주문 날짜를 함께 보고싶네."

먼저 가장 기본적인 조인은 내부조인이다. 두 테이블을 연결할 때, **양쪽 테이블에 모두 공통으로 존재하는 데이터만을 결과로 보여준다.** 기준이 되는 컬럼(예: `orders.user_id` 와 `users.user_id` )의 값이 서로 일치하는 행들만 짝을 지어주는 것이다.


`orders` 테이블에 `user_id` 가 존재하고, 연결되는 `users` 테이블에도 해당 `user_id` 를 가진 사용자가 존재할 때만 결과에 포함된다.

* `orders` 테이블에 `user_id` 가 1인 주문이 있고 `users` 테이블에 `user_id` 가 1인 회원이 있다면 둘은 함께 결과에 포함된다.
* `orders` 테이블에 `user_id` 가 99인 주문이 있지만 `users` 테이블에 `user_id` 가 99인 회원이 없다면, 결과에서 제외된다. (실제로는 데이터 무결성을 위해 외래 키 FOREIGN KEY 제약조건을 사용하므로 이런 경우는 발생하지 않는다.)

```mysql
SELECT 컬럼1, 컬럼2, ...
FROM 테이블A
INNER JOIN 테이블B
ON 테이블A.연결컬럼 = 테이블B.연결컬럼;
```


* `FROM`: 기준이 되는 첫 번째 테이블을 지정한다.
* `INNER JOIN`: 연결할 두 번째 테이블을 지정한다.
* `ON`: **조인에서 가장 중요한 부분이다.** 두 테이블을 어떤 조건으로 연결할지 명시하는 연결고리다. `ON` 절의 조건이 참(true)이 되는 행들만 결과에 포함된다.

### 1단계: 두 테이블을 그대로 연결하기

먼저 `orders` 테이블과 `users` 테이블을 `orders.user_id` 와 `users.user_id` 를 기준으로 연결해서 테이블을 합친다.
```mysql
SELECT *
FROM orders
INNER JOIN users ON orders.user_id = users.user_id;
```

![](https://i.imgur.com/vwfu9Jk.png)

데이터베이스는 `orders` 테이블과 `users` 테이블을 조회한다.

1. `JOIN ON` 에 의해 `orders` 의 `user_id` 와 `users` 의 `user_id` 를 기준으로 조인한다.
2. `orders` 의 `user_id` 의 값으로 `users` 의 `user_id` 항목을 찾고 연결한다.
3. `order_id:1` 의 경우 `user_id:1` 이다. 따라서 `users` 의 `user_id:1` 항목과 연결한다.
4. `order_id:2` 의 경우 `user_id:1` 이다. 따라서 `users` 의 `user_id:1` 항목과 연결한다.
5. `order_id:3` 의 경우 `user_id:2` 이다. 따라서 `users` 의 `user_id:2` 항목과 연결한다.

`user_id` 컬럼이 두 번 나타나는 이유는 `orders` , `users` 두 테이블 모두에 존재하기 때문이다.  SELECT에 `*` 대신 컬럼을 직접 나열하는 경우 `user_id` 처럼 중복으로 나타나는 컬럼은 테이블 명을 지정해주어야 한다.

### 2단계: 필요한 컬럼만 선택하고, `WHERE`로 필터링하기

`SELECT *` 는 구조를 파악하는 데는 좋지만, 실제 보고서에는 불필요한 정보가 너무 많다. 이제 대표님의 요구사항에 맞게 '고객 ID', '고객 이름', '주문 날짜'만 선택하고, `WHERE` 절을 추가하여 주문이 완료된 `COMPLETED` 상태의 주문만 필터링할수있다.

```mysql
SELECT
	users.user_id, -- 테이블 명 생략 불가
	users.name, -- 테이블 명 생략 가능
	orders.order_date -- 테이블 명 생략 가능
FROM orders
INNER JOIN users ON orders.user_id = users.user_id
WHERE orders.status = 'COMPLETED';
```

![](https://i.imgur.com/69WS9hA.png)


* 여기서 `users.user_id` 는 `테이블명.컬럼명` 형식으로 작성한 것을 볼 수 있다.
* `user_id` 처럼 `orders` , `users` 두 테이블에 이름이 같은 컬럼이 있을 경우, 어떤 테이블의 `user_id` 를 말하는지 명확히 지정해주어야 한다. 그렇지 않으면 오류가 발생한다. (오류 메시지: `Column 'user_id' in field list is ambiguous`: `user_id` 필드가 모호하다는 오류 메시지)
* `name` , `order_date` 의 경우 한 테이블에만 존재하기 때문에 모호함이 발생하지는 않는다. 이 경우 앞의 테이블명을 생략할 수 있다.
* 실무에서는 어떤 테이블의 필드인지 명시하는 것이 가독성을 높이고, 컬럼의 소속을 쉽게 인지할 수 있기 때문에 사용하는 것을 권장한다. (참고로 뒤에서 설명할 테이블 별칭과 함께 사용하는 것이 좋다.)

### 조인 순서

`FROM/JOIN (테이블 결합)` → `WHERE (조건 필터링)` → `SELECT (컬럼 선택)`

1. `FROM` / `JOIN` : 가장 먼저 `FROM` 절의 `orders` 테이블과 `INNER JOIN`으로 연결된 `users` 테이블을 연결하기위해 `ON` 절에 명시된 `orders.user_id = users.user_id` 조건을 만족하는 행들을 결합하여 하나의 큰 가상 테이블을 생성한다.
2. `WHERE` : `JOIN` 을 통해 생성된 가상 테이블에서 `WHERE` 절의 조건인 `orders.status = 'COMPLETED'` 를 족하는 행들만 필터링한다. 즉, `COMPLETED` 상태의 주문 데이터만 남게 된다.
3. `SELECT` : 마지막으로, 필터링된 결과에서 `SELECT` 절에 명시된 `users.user_id` , `name` 과 `order_date` 컬럼을 추출하여 최종 결과를 반환한다.

> **쿼리** **최적화기** (**쿼리** **옵티마이저**)

사용자와 데이터베이스 간의 논리적 순서는 일종의 약속이지만, 데이터베이스 내부의 쿼리 최적화기(Query Optimizer)는 쿼리를 더 효율적인 방식으로 실행한다.

예를 들어, `orders` 테이블에서 `COMPLETED` 상태의 행만 먼저 선택한 다음, 남은 행을 기준으로 `users` 테이블과 조인하는 방식으로 진행하면 조인 대상이 줄어들어 성능이 더 최적화 될 수 있다.

쿼리 최적화기를 통해 실제 물리적인 실행 순서는 달라질 수 있지만 어떻게 작동하든 최종 결과는 논리적인

순서와 동일하다. 하지만 데이터베이스의 최적화 방식을 잘 이해하면 같은 결과를 얻으면서도 조회 성능을 최적화할 수 있다.


### 조입과 집합

내부 조인(`INNER JOIN` )은 두 테이블의 교집합을 찾는 것과 같다.

두 집합(테이블)에서 공통된 원소(연결 컬럼의 값이 일치하는 데이터)만을 결과로 반환하기때문이다.

위의 예시에서 `INNER JOIN` 은 A 집합과 B 집합에 모두 포함된 `user_id` 에 해당하는 데이터만을 결합하여 보여준다.

### 내부 조인과 조인 방향

**내부 조인은 양방향이다.** A 테이블과 B 테이블이 있다고 하면, A -> B로 조인할 수 있다면 반대로 B -> A로 조인할수있다. 내부 조인은 두 테이블 간의 교집합을 찾는 연산이기 때문에 **결과는 항상 동일**하다.

### 실무 팁: 조인 순서는 언제 중요할까?

내부 조인에서는 결과가 같으므로 어떤 순서로 작성해도 무방하다. 하지만 **쿼리를 읽는 사람의 입장**에서 어떤 데이터가중심이 되는가에 따라 순서를 정하면 가독성이 높아진다.

* 주문 목록을 중심으로 고객 정보를 추가하고 싶다면 `FROM orders JOIN users`
* 고객 목록을 중심으로 주문 정보를 조회하고 싶다면 `FROM users JOIN orders`

### 가독성을 높이는 테이블 별칭(Alias)

앞선 쿼리들을 보면 `users.user_id` , `orders.status` 처럼 테이블 이름을 계속 반복해서 작성해야 했다. 쿼리가 길어지고 복잡해질수록 이는 매우 번거롭고 가독성을 떨어뜨린다.

이럴 때 사용하는 것이 바로 테이블 별칭(Alias)이다. `AS` 키워드를 사용하거나, `AS` 를 생략하고 한 칸 띄우고 원하는 별칭을 붙여주면 된다.

```sql
SELECT
	u.user_id,
	u.name,
	o.order_date
FROM orders AS o
INNER JOIN users AS u ON o.user_id = u.user_id
WHERE o.status = 'COMPLETED';
```

* `orders AS o` : `orders` 테이블에 `o` 라는 별칭을 붙였다.
* `users AS u` : `users` 테이블에 `u` 라는 별칭을 붙였다.
* 이제 `orders.status` 대신 `o.status` , `users.name` 대신 `u.name` 과 같이 간결하게 컬럼을 지정할 수 있다.

### 실무에서는 테이블 별칭 `AS` 생략

테이블 이름 뒤에 오는 별칭은 문법적으로 혼동의 여지가 거의 없다. 예를 들어, `FROM employees e` 는 `FROM employees AS e` 와 동일하게 작동하며, 더 짧고 깔끔하게 보인다. 따라서 코드를 더 간결하게 만들기 위해 `AS` 를 생략하는 경우가 많다.

실무에서는 테이블 별칭을 붙일 때 `AS` 키워드를 생략하는 경우가 더 많다. 테이블 별칭의 `AS` 를 생략하고, 추가로 `INNER JOIN` 의 `INNER` 도 생략했다. 

```sql
SELECT
	u.user_id,
	u.name,
	o.order_date
FROM orders o
JOIN users u ON o.user_id = u.user_id
WHERE o.status = 'COMPLETED';
```

### 실무에서는 컬럼 별칭 `AS` 사용

반면, 컬럼 목록에서는 `AS` 를 생략하면 어떤 것이 원래 컬럼 이름이고 어떤 것이 별칭인지 즉시 파악하기 어려울 수 있다. 특히 여러 컬럼을 나열하거나 복잡한 함수를 사용할 때 `AS` 를 명시적으로 써주면 코드의 의도를 명확하게 전달하여 가독성을 크게 향상시킨다.

```sql
-- 가독성이 낮은 예시
SELECT salary * 12 annual_salary

-- 가독성이 높은 예시
SELECT salary * 12 AS annual_salary
```

