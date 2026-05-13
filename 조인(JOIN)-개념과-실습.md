## 무결성 제약 조건

### 기본 키(Primary Key)

기본키는 여러 후보키(유일하게 식별 가능한) 중에서 단 하나로 선정해서 사용한다. **즉, PK는 테이블 내에서 절대로 중복될 수 없다.** 그리고 여기서 단 하나란 속성의 집합인 복합키(Composite Key)도 가능하다. (ex 고객번호, 도서번호)

### 외래키 (Foreign Key)

**외래키(FK)는 다른 테이블에서 기본키(PK)를 참조하는 속성이다. 이렇게 다른 테이블의 기본키(PK)를 참조해서 관계를 표현한다.**

데이터의 일관성을 유지하기위해서 **테이블에서 PK 값이 변경되면 이 기본키를 참조하는 FK도 변경**되어야한다. 

즉, FK는 PK를 참조하고 PK는 FK를 참조하지 않으므로, PK와 달리 FK의 **중복값이나 `NULL`을 허용**한다. 그리고 FK는 자기 자신의 PK값도 참조할수있다.

### 대리키(Surrogate Key/Artificial Key)

여러 속성을 구성되어 복잡하거나 기본키(PK)가 보안이 중요할때처럼 마땅한 기본키가 없을때 대리키를 만들어서 사용한다. 대리키 사용 이유는 아래와 같다.
#### 1. 다른 테이블의 다수 컬럼 참조 

예를들어, 주문 테이블에 고객번호와 도서번호를 기본키로 설정한다면, 관계를 맺은 배송 테이블에서도 항상 고객 번호와 도서번호로 FK도 여러개의컬럼으로 참조해야한다.
```mysql
CREATE TABLE shipment (
    shipment_id BIGINT PRIMARY KEY,
    
    customer_id BIGINT,
    book_id BIGINT,

    FOREIGN KEY (customer_id, book_id)
        REFERENCES orders(customer_id, book_id)
);
```

#### 2. JOIN 조건 증가

```mysql
SELECT *
FROM shipment s
JOIN orders o
  ON s.customer_id = o.customer_id
 AND s.book_id = o.book_id;
```

#### 3. 모든 하위 테이블이 복합 키를 전파받음

```bash
orders
  ↓
shipment
  ↓
shipment_item
  ↓
refund
```

---
## 조인(Join)의 필요성

### 요구사항

"최근 주문 현황을 고객 이름과 상품명을 포함해서 보고서 추출"하는 요구사항을 받았다. 그런데`orders` 테이블에는 고객 이름과 상품명이 없다. 이 테이블만 보고서는 `user_id` 가 1인 고객이 누구인지, `product_id` 가 4인 상품이 무엇인지 바로 알 수가 없다. 결국 다음과 같은 추가 과정이 필요하다.

* 고객 이름을 구하기 위해서는 `users` 테이블을 통해 `user_id` 에 해당하는 고객명을 하나하나 직접 찾아야 한다.
* 상품명을 구하기 위해서는 `products` 테이블을 통해 `product_id` 에 해당하는 상품명을 하나하나 직접 찾아야 한다.

### 질의

여러 테이블에 나누어 저장하지 말고 처음부터 하나의 큰 테이블에 주문 정보, 고객 정보, 상품 정보를 모두 저장하면 좋을까?

### 대답

만약 모든 데이터를 하나의 테이블에 저장한다면?

| order_id | order_date | user_name | user_email | product_name  |  price | quantity |
| -------: | ---------- | --------- | ---------- | ------------- | -----: | -------: |
|        1 | 2025-06-10 | 션         | sean@...   | 프리미엄 게이밍 마우스  |  75000 |        1 |
|        2 | 2025-06-10 | 션         | sean@...   | 관계형 데이터베이스 입문 |  28000 |        2 |
|        3 | 2025-06-11 | 네이트       | nate@...   | 기계식 키보드       | 120000 |        1 |
|      ... | ...        | ...       | ...        | ...           |    ... |      ... |

#### 데이터 중복 (Redundancy)

'션' 고객이 상품을 100번 주문했다고 생각해 보자. 그의 이름, 이메일, 주소 정보가 100번이나 불필요하게 반복 저장된다. 이건 **매우 큰 저장 공간**의 낭비다.

#### 갱신 이상 (Update Anomaly)

만약 '션' 고객이 이메일 주소를 변경했다고 가정해 보자. 우리는 '션'이 주문한 100개의 주문 데이터를 모두 찾아서 이메일 정보를 일일이 새로운 주소로 변경해야 한다. 게다가 어떤 주문에서는 고객의 이메일이 예전 주소로, 다른 주문에서는 새 주소로 저장되어 데이터의 일관성이 깨져버린다.

#### 삽입 이상 (Insertion Anomaly)

우리 쇼핑몰에 아직 아무도 주문하지 않은 새로운 상품 '초경량 노트북'을 등록하고 싶다. 하지만 이 테이블 구조에 '주문'이 발생해야만 데이터를 추가할 수 있다. 주문한 사람이 없으니, 상품 정보조차 등록할 수 없는 말도 안되는 상황이 발생한다.

#### 삭제 이상 (Deletion Anomaly)

'이순신' 고객이 딱 한 번 주문한 기록이 있다고 하자. 만약 회사 정책상 이 주문 기록을 삭제해야 한다면 어떻게 될까? 주문 데이터를 삭제하는 순간, '이순신' 고객의 이름, 이메일, 주소 정보까지 데이터베이스에서 영원히 사라져버릴 수 있다. 우리는 단지 주문 내역 하나를 지웠을 뿐인데, 소중한 고객 정보까지 잃게 되는 것이다.


### 결론

위의 문제들 때문에 우리는 데이터베이스를 설계할 때 **정규화(Normalization)** 라는 과정을 거친다. 정규화는 **데이터의 중복을 최소화**하고, **데이터의 일관성을 해치는 '이상 현상'들을 방지**하기 위해 데이터를 논리적인 단위로 분리하는 과정이다.

**그래서 잘 관리하기 위해 분리시킨 데이터에서 의미 있는 정보를 얻으려면, 이 흩어진 데이터를 다시 통합해야한다.** "어떤 고객이 어떤 상품을 주문했는지"와 같은 통합된 보고서를 만들기 위해, 분리된 테이블들을 다시 연결해야 하는 것이다. 이때 사용하는 기술이 조인(`JOIN`)이다.

**조인은 두 개 이상의 테이블을 특정 컬럼을 기준으로 연결해서 하나의 테이블인것처럼 제공하는 기능이다.** 보통 테이블을 설계할 때 연결고리로 사용하는 **기본 키(Primary Key)** 와 **외래 키(Foreign Key)**를 사용해 이들을 합친다.

---
## 내부 조인 ( INNER JOIN)

### 개념

먼저 가장 기본적인 조인(JOIN)은 내부조인이다. 두 테이블을 연결할 때, **양쪽 테이블에 모두 공통으로 존재하는 데이터만을 결과로 보여준다.** 즉, 교집합을 수행한 결과이다.
![](https://i.imgur.com/hXfyTOr.png)

### JOIN 문 쿼리

```mysql
SELECT 컬럼1, 컬럼2, ...
FROM 테이블A
INNER JOIN 테이블B
ON 테이블A.연결컬럼 = 테이블B.연결컬럼;

SELECT
	u.user_id,
	u.name,
	o.order_date
FROM orders AS o
INNER JOIN users AS u ON o.user_id = u.user_id
WHERE o.status = 'COMPLETED';
```

* `FROM`: 기준이 되는 첫 번째 테이블을 지정한다.
* `INNER JOIN`: 연결할 두 번째 테이블을 지정한다.
* `ON`: **조인에서 가장 중요한 부분이다.** 두 테이블을 어떤 조건으로 연결할지 명시하는 연결고리다. `ON` 절의 조건이 참(true)이 되는 행들만 결과에 포함된다.

### JOIN 순서

1. `FROM`: 먼저 기준 테이블을 선택
2. `JOIN`: 기준 테이블과 `INNER JOIN`으로 연결된 테이블을 연결하기위해 `ON` 절에 명시된 **조건을 만족하는 행들을 결합하여 하나의 큰 가상 테이블을 생성**한다.
3. `WHERE`: `JOIN` 을 통해 생성된 가상 테이블에서 `WHERE` 절의 **조건을 충족하는 행들만 필터링**한다. 즉, `COMPLETED` 상태의 주문 데이터만 남게 된다.
4. `SELECT`: 필터링된 결과에서 `SELECT` 절에 명시된 컬럼(들)을 추출하여 최종 결과를 반환한다.

> **쿼리** **최적화기** (**쿼리** **옵티마이저**)

사용자와 데이터베이스 간의 논리적 순서는 일종의 약속이지만, 데이터베이스 내부의 쿼리 최적화기(Query Optimizer)는 쿼리를 더 효율적인 방식으로 실행한다.

예를 들어, `orders` 테이블에서 `WHERE`절에서 `COMPLETED` 상태의 행만 먼저 선택한 다음, 남은 행을 기준으로 `users` 테이블과 조인하는 방식으로 진행하면 조인 대상이 줄어들어 성능이 더 최적화 될 수 있다.

쿼리 최적화기를 통해 실제 물리적인 실행 순서는 달라질 수 있지만 어떻게 작동하든 최종 결과는 논리적인 순서와 동일하다. 하지만 데이터베이스의 최적화 방식을 잘 이해하면 같은 결과를 얻으면서도 조회 성능을 최적화할 수 있다.

---
## 외부 조인 (OUTER JOIN)

### 개념

내부 조인(INNER JOIN)은 두 테이블간에 동일한 컬럼 값이 있을때만 합친다. 그러나 테이블에 동일한 컬럼 값이 없을 경우에는 내부 조인시 결과값이 누락된다. 이렇게 한쪽 테이블에는 데이터가 있지만 다른 한쪽에는 없을때 외부 조인(OUTER JOIN)을 사용하면 결과값을 도출할수있다.

**외부 조인의 핵심은 `From`절로 '기준 테이블'을 정하는 것이다.** `LEFT OUTER JOIN` 은 왼쪽 테이블을, `RIGHT OUTER JOIN` 은 오른쪽 테이블을 기준으로 정한다. 

### LEFT OUTER JOIN

LEFT OUTER JOIN: 교집합 영역 + 왼쪽 영역을 모두 포함 
![](https://i.imgur.com/c102IvQ.png)

1. 왼쪽 테이블의 모든 데이터를 결과에 포함시킨다.
2. `ON` 조건에 맞는 데이터를 오른쪽 테이블에서 찾아 옆에 붙여준다.
3. 만약 오른쪽 테이블에 짝이 맞는 데이터가 없다면, 그 자리는 `NULL` 값으로 채워진다.


EX) '한 번도 주문하지 않은 고객' 찾기

```mysql
select u.user_id, u.name, o.user_id, o.order_id
from users u
left join orders o on u.user_id = o.user_id
where o.user_id is NULL
order by u.user_id;
```

* 왼쪽 테이블: `users`
* 오른쪽 테이블: `orders`

주문 정보가 `NULL` 인 고객이 바로 '한 번도 주문하지 않은 고객'이다. 그러므로 `order` 테이블에서 `user_id`가 `NULL`인 ROW를 도출해야한다.

### RIGHT OUTER JOIN

RIGHT OUTER JOIN: 교집합 영역 + 오른쪽 영역을 모두 포함 
![](https://i.imgur.com/m4u2cKl.png)

1. 오른쪽 테이블의 모든 데이터를 결과에 포함시킨다.
2. `ON` 조건에 맞는 데이터를 왼쪽 테이블에서 찾아 붙인다.
3. 마찬가지로 왼쪽 테이블에 짝이 맞는 데이터가 없다면, 그 자리는  `NULL`로 채워진다.


EX) '단 한 번도 팔리지 않은 상품' 찾기

```mysql
SELECT
	p.product_id,
	p.name,
	p.price,
	o.product_id,
	o.order_id
FROM orders AS o
RIGHT JOIN products AS p ON o.product_id = p.product_id
where o.order_id is NULL;
```

* 왼쪽 테이블: `orders`
* 오른쪽 테이블: `product`

`RIGHT JOIN` 은 테이블의 순서를 바꾸면 언제나 `LEFT JOIN`으로 동일하게 표현할 수 있다. 

### 정리

* `LEFT JOIN` 은 기준 테이블이 `FROM` 절에 먼저 나오므로 더 읽기 편하다. 그러므로  `LEFT JOIN`을 기본으로 사용하는 것이 더 명확하다.
* `NULL`인 값을 필터링 할때, 해당 데이터가 없는 테이블의 컬럼으로 `WHERE`절 조건 건다

---
## 조인 (JOIN) 결과와 원리

### 조인 결과의 특성

두 테이블을 조인 할때, 행(ROW)이 늘어나거나 그대로거나 2가지 현상이 발생한다.

### 조인시 데이터가 증가하는 경우

* 기준으로 정한 테이블의 한 행이 다른 테이블의 여러 행과 연결된다면 조인 결과의 행이 늘어난다.
* 한 행이 다른쪽의 단 하나의 행과 연결되거나  아무 행도 연결되지 않는다면 행의 수는 늘어나지않는다.

이러한 현상의 테이블간의 참조관계에서 비롯된다. 바로 PK와 FK의 관계에 의해서 발생한다.

### PK와 FK의 관계에 따른 조인의 원리

FK는 PK를 참조하고 PK는 FK를 참조하지 않는다. 따라서 PK와 달리 FK의 **중복값이나 NULL을 허용**한다. 

조인시 FK로 참조하는 테이블을 기준으로 잡으면 기존보다 행의 수는 증가하지않는다. **연결할려는 테이블의 PK는 중복되지 않기 때문이다.**  (**FK -> PK 조인**: `to-One`)

반면에 PK로 참조 당하는 테이블을 기준으로 삼으면 행의 수는 증가할수있다. **연결할려는 테이블의 FK로 참조하는 중복 행이 추가될수있기 때문이다.** (**PK -> FK**: `to-Many`)

**결론은 조인시 FK를 사용해서 참조하는 테이블을 기준으로 잡으면 기존보다 행의 수는 증가하지않는다.** 


### 조인시 기준 테이블의 행 증가 확인

#### 테이블의 기존 행 

`users` 테이블에 `user_id`가 `1`인 행 조회: 1개 존재
```mysql
SELECT user_id, name, email
FROM users
WHERE user_id = 1;
```
![](https://i.imgur.com/mRNPU85.png)

`order` 테이블에 `user_id`가 `1`인 테이블 조회: 2개 존재
```mysql
SELECT order_id, product_id, user_id
FROM orders
WHERE user_id = 1;
```
![](https://i.imgur.com/MYsikXK.png)

#### FK를 사용해서 참조하는 테이블을 기준으로 조인 수행

`order` 테이블 기준으로 내부 조인 수행: 기존과 동일하게 `user_id`가 `1`인 행의 개수 2개 존재
```mysql
SELECT
o.order_id,
o.product_id,
o.user_id AS orders_user_id,
u.user_id AS users_user_id,
u.name,
u.email
FROM orders o
JOIN users u ON o.user_id = u.user_id
WHERE o.user_id = 1;
```
![](https://i.imgur.com/NEpt43O.png)

#### FK를 사용해서 참조하는 테이블을 기준으로 조인 과정

![](https://i.imgur.com/vNMoz8v.png)

1. 기준 테이블인 `orders` 에는 '션'의 **주문이 2행** 있다 (`order_id: 1` , `order_id: 2` )
2. 첫 번째 주문(`order_id: 1` )의 `user_id` 는 1이다. 이 값은 `users` 테이블에서 PK가 1인 '션'의 **단일 행과 매칭된다.**
3. 두 번째 주문(`order_id: 2` )의 `user_id` 역시 1이다. 이 값도 `users` 테이블에서 PK가 1인 '션'의 동일한 **단일 행과 매칭**된다.
4. **각 주문 행이 오직 하나의 고객 행과 연결되므로, 기준 테이블(`orders` )의 행 수가 그대로 유지된다.**

#### PK로 참조 당하는 테이블을 기준으로 조인 수행

`user` 테이블 기준으로 내부 조인 수행: `user_id`가 `1`인 행의 개수 기존보다 1개 늘어남
```mysql
SELECT
u.user_id AS users_user_id,
u.name,
u.email,
o.order_id,
o.product_id,
o.user_id AS orders_user_id
FROM users u
JOIN orders o ON u.user_id = o.user_id
WHERE u.user_id = 1;
```

![](https://i.imgur.com/3vZepCw.png)


####  PK로 참조 당하는 테이블을 기준으로 조인 과정

![](https://i.imgur.com/OCqyFvG.png)

1. 기준 테이블인 `users` 에는 '션'의 정보가 **단 1행 있다.**
2. 이 '션'의 `user_id: 1` 과 일치하는 행을 `orders` 테이블에서 찾는다.
3. `orders` 테이블에는 `user_id` 가 1인 주문이 **2**개(`order_id: 1` , `order_id: 2` ) 있다.
4. **`users` 의 '션' 정보 1행이 `orders` 의 2개 행과 관계를 맺어야 한다.**
5. 데이터베이스는 관계를 표현하기 위해 '션'의 정보 행을 **복제**하여 각 주문에 맞추어 하나씩 붙인다.
	* '션' 정보 (복제본 1) + 첫 번째 주문 정보
	* '션' 정보 (복제본 2) + 두 번째 주문 정보
6. 결과적으로 1개의 행이 2개의 행으로 늘어난다.

### 정리

부모 테이블의 한 행이 자식 테이블의 **여러 행과 관계를 맺을 때**, 그 관계의 수만큼 **행이 복제**되어 결과가 늘어나는 것이다.

* 부모 테이블: PK가 참조당하는 테이블
* 자식 테이블: FK로 참조하는 테이블

### 잘못된 조인시 파급 효과

만일 모든 고객과 그들의 주문 정보를 보기 위해 `FROM users JOIN orders` 를 수행하고나서 고객의 명수를 세기 위해 `COOUNT(user_id)`를 수행하면 결과값이 의도대로 나오지않느다. 이렇게 조인 후 집계처리를 할때 문제가 발생한다.

따라서 **어떤 테이블을 기준으로 지정해서 조인**할건지 생각하여 행의 중복이 발생하지 않도록해야한다. 이는 **데이터 연산 오류**와 **복제 비용의 증가**로 이어진다.

---
## 6. 셀프 조인 (SELF JOIN)

### 개념

자기 참조 관계를 가진 테이블 구조에서 데이터를 한 번의 쿼리로 조회하기 위해 사용하는 기술이 바로 `SELF JOIN` 이다.

### SELF JOIN의 필요성

회사 조직도를 관리하는 `employees` 테이블을 예로 들어보자. 이 테이블에는 모든 직원의 정보가 들어있다. **그런데 각 직원의 '상사' 또한 우리 회사의 '직원'이다.**  즉, 상사 정보 역시 `employees` 테이블 안에 들어있다.
```sql
CREATE TABLE EXISTS employees (  
      employee_id  BIGINT AUTO_INCREMENT PRIMARY KEY,  
      name         VARCHAR(255) NOT NULL,  
      manager_id    BIGINT NULL, -- 관리자는 NULL 값을 가질수있음  
      CONSTRAINT fk_employees_manager FOREIGN KEY (manager_id) REFERENCES employees (employee_id) -- SELF JOIN  
);
```

이렇게 한 테이블 안에서 자신의 컬럼(`manager_id` )이 같은 테이블의 다른 컬럼(`employee_id` )을 참조하는 구조를 '**자기 참조 관계**'라고한다.

**여기서 "각 직원의 이름과 바로 위 직속 상사의 이름을 나란히 함께 출력하려면 어떻게 해야 할까?"**

'홍사원'(`employee_id: 6` )의 `manager_id` 는 4라면, 이 상사의 이름을 알기위해서 다시 이 테이블에서 `id` 가 4 인 직원을 찾아야 한다. 이럴때 자기 참조 관계로 조인하는 것이 `SELF JOIN`이다.

### SELF JOIN 원리

SQL이 이 기법을 가능하게 하는 핵심 원리는 바로 **테이블 별칭(Alias)** 에 있다. 하나의 테이블에 서로 다른 별칭을 두개 부여함으로써, **데이터베이스가 이들을 마치 다른 두 개의 테이블인 것처럼 인식**하게 만드는 것이다.

`e` 테이블의 `manager_id` 와 `m` 테이블의 `employee_id` 가 같은 것들을 연결 (`JOIN`)해서 이름(`e.name` )과 상사의 이름(`m.name` )을 하나의 행으로 도출할수있다.
* `e` 테이블: 모든 직원의 목록
* `m` 테이블: 모든 상사의 목록 (실체는 똑같은 `employees` 테이블)

### INNER JOIN으로 SELF JOIN 

상사가 있는 모든 직원과 상사의 이름 조인
```mysql
SELECT
e.name AS employee_name,
m.name AS manager_name
FROM
employees e
JOIN
employees m ON e.manager_id = m.employee_id;
```

상사가 없는 `김회장`은 출력되지 않음 
![](https://i.imgur.com/vc7bUYV.png)

### OUTER JOIN으로 SELF JOIN 

모든 직원과 상사의 이름 조인
```mysql
SELECT
e.name AS employee_name,
m.name AS manager_name
FROM
employees AS e
LEFT JOIN
employees AS m ON e.manager_id = m.employee_id;
```

상사가 없는 `김회장`도 출력
![](https://i.imgur.com/FhqlQIi.png)

### 결론

SELF JOIN은 속성일 동일한데 계층이 필요한 경우에 사용한다. 예를들어, 조직도, 웹사이트의 카테고리와 서브카테고리, 게시판의 원본 글과 답변 글 같은 데이터를 다룰 때 반드시 필요한 기술이다. 

---
## 크로스 조인 (CROSS JOIN)

### 개념

`CROSS JOIN` 은 조인 조건 없이 한쪽 테이블의 모든 행을 다른 쪽 테이블의 모든 행과 하나씩 전부 연결하는, 가장 단순한 조인 방식이다. 연결고리가 없기 때문에 `ON` 절을 사용하지 않는다.

### 크로스 조인(CROSS JOIN)의 필요성

쇼핑몰에서 새로운 기본 티셔츠를 판매하려고 한다. 사이즈는 `S, M, L, XL` 네 종류이고 색상은 `Red, Blue, Black` 세 종류이다. 판매를 시작하기 전에, 재고 관리를 위해 가능한 모든 사이즈와 색상 조합을 담은 상품 마스터 데이터를 미리 생성할려고한다.

이 업무는 'S 사이즈이면서 Red 색상인 상품', 'M 사이즈이면서 Red 색상인 상품' ... 'XL 사이즈이면서 Black 색상인 상품'까지 생각할 수 있는 모든 경우의 수를 목록으로 만들어야 한다. `sizes` 테이블과 `colors` 테이블 사이에는 미리 정해진 연결고리(`ON` 조건)가 없다. 우리는 이 둘을 강제로 조합해야 한다. 

이러한 상황에서 사용하는 것이 크로스 조인(CROSS JOIN)이다.

### 예시

#### 상품 옵션 조합 + 상품명 자동 생성

```mysql
-- CONCAT: 문자열 붙이는 함수
select 
CONCAT('기본티셔츠-', c.color, '-', s.size) AS product_name,
s.size,
c.color
from sizes s
cross join colors c;
```

![](https://i.imgur.com/Ie5JENf.png)

**CROSS JOIN의 개념과 카테시안 곱 (Cartesian Product)**
* A 테이블: n개 행
* B 테이블: m개 행
* CROSS JOIN시 m x n개 행


#### `INSERT`로 상품 마스터 데이터 구축

`CROSS JOIN`으로 만든 상품 옵션 조합을 새로운 테이블에 저장

1. 티셔츠 상품에 대한 모든 사이즈와 색상 조합을 저장할 `product_options` 테이블 생성

```mysql
CREATE TABLE product_options (
option_id BIGINT AUTO_INCREMENT,
product_name VARCHAR(255) NOT NULL,
size VARCHAR(10) NOT NULL,
color VARCHAR(20) NOT NULL,
PRIMARY KEY (option_id)
);
```


2. 모든 상품 조합 옵션을 삽입 :  `CROSS JOIN` 의 결과를 `product_options` 테이블에 `INSERT` 
	* `INSERT INTO ... SELECT` 는 `SELECT` 문으로 조회된 결과를 즉시 다른 테이블에 삽입하는 기능
	* 대량의 초기 데이터를 효율적으로 구축하거나, 기존 데이터를 가공하여 새로운 테이블에 저장 가능

```mysql
INSERT INTO product_options (product_name, size, color)
SELECT
CONCAT('기본티셔츠-', c.color, '-', s.size) AS product_name,
s.size,
c.color
FROM
sizes AS s
CROSS JOIN
colors AS c;
```

![](https://i.imgur.com/xCkgKu2.png)

### 결론

`CROSS JOIN` 은 단순히 데이터를 조합하는 것을 넘어, 새로운 데이터 세트를 만들거나 초기 시스템을 구축할때 유용하다.

하지만 실제로는 아주 신중하게 사용해야하는 조인이다. 조인하는 테이블의 행을 모두 곱한 만큼 추가되기 때문이다. 해당 쿼리를 실행하는 순간 데이터베이스에 부하가 걸려서 응답을 멈추거나 다운될수있다.