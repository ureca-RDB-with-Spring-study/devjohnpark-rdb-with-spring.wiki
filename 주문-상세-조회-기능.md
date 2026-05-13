## 주문 상세 조회
### DB 스키마 관계

users (user_id PK) <- orders (user_id, product_id) -> products (product_id PK)

### INNER JOIN 쿼리

```sql
SELECT o.order_id,
       u.name AS user_name,
       p.name AS product_name,
       o.quantity,
       o.order_date,
       o.status
FROM orders o
INNER JOIN users u ON o.user_id = u.user_id
INNER JOIN products p ON o.product_id = p.product_id
WHERE o.order_id = ?
```

### INNER JOIN 수행 방식

- `orders`를 기준으로 `users`, `products`를 조인한다.
- `INNER JOIN`이므로 `orders`에 연결된 `users` 또는 `products`가 존재하지 않으면 결과가 반환되지 않는다.
- `u.name AS user_name`, `p.name AS product_name`으로 별칭을 지정해 두 테이블의 `name` 컬럼 이름 충돌을 방지한다.

### 애플리케이션 Repository 계층의 SQL 실행 로직 

```java
@Repository  
public class OrderRepository {  
  
    private final JdbcTemplate jdbcTemplate;  
  
    public OrderRepository(JdbcTemplate jdbcTemplate) {  
        this.jdbcTemplate = jdbcTemplate;  
    }  
  
    // RowMapper로 ResultSet → Entity 변환  
    private static final RowMapper<Order> ROW_MAPPER = (rs, rowNum) -> new Order(  
            rs.getLong("order_id"),  
            rs.getLong("user_id"),  
            rs.getLong("product_id"),  
            rs.getInt("quantity"),  
            rs.getTimestamp("order_date") != null  
                    ? rs.getTimestamp("order_date").toLocalDateTime()  
                    : null,  
            rs.getString("status")  
    );  
    
    // orders, users, products 세 테이블을 INNER JOIN해서 주문 상세 정보를 조회한다  
    // INNER JOIN을 사용하므로 연결된 유저 또는 상품이 존재하지 않으면 결과가 반환되지 않는다  
    public Optional<OrderDetailResponse> findDetailById(Long id) {  
        String sql = """  
                SELECT o.order_id, u.name AS user_name, p.name AS product_name,  
                       o.quantity, o.order_date, o.status  
                FROM orders o  
                INNER JOIN users u ON o.user_id = u.user_id       -- orders.user_id = users.user_id  
                INNER JOIN products p ON o.product_id = p.product_id  -- orders.product_id = products.product_id  
                WHERE o.order_id = ?  
                """;  
        try {  
            // queryForObject: 단건 조회. 결과가 없으면 EmptyResultDataAccessException 발생  
            return Optional.ofNullable(jdbcTemplate.queryForObject(sql, (rs, rowNum) -> new OrderDetailResponse(  
                    rs.getLong("order_id"),  
                    rs.getString("user_name"),    // users.name을 AS user_name으로 별칭 지정해서 가져옴  
                    rs.getString("product_name"), // products.name을 AS product_name으로 별칭 지정해서 가져옴  
                    rs.getInt("quantity"),  
                    // order_date는 DB에서 DATETIME으로 저장되므로 Timestamp → LocalDateTime 변환 필요  
                    // DEFAULT CURRENT_TIMESTAMP로 설정되어 있어 실제로 null이 오지는 않지만 방어적으로 처리  
                    rs.getTimestamp("order_date") != null  
                            ? rs.getTimestamp("order_date").toLocalDateTime()  
                            : null,  
                    rs.getString("status")  
            ), id));  
        } catch (EmptyResultDataAccessException e) {  
            // 해당 order_id가 없을 때 예외 대신 빈 Optional을 반환해 호출부에서 유연하게 처리하도록 한다  
            return Optional.empty();  
        }  
    }  
}
```

---
## SQL 실행 순서에 따른 테이블 구조 변화

### 논리적 실행 순서

SQL 표준이 정의하는 처리 순서는 아래와 같다.

```
FROM → JOIN → WHERE → SELECT
```

#### 1. FROM: 기준 테이블 로드

```
orders
order_id | user_id | product_id | quantity | order_date          | status
---------|---------|------------|----------|---------------------|-------
42       | 3       | 7          | 2        | 2026-05-13 10:00:00 | PAID
1        | 5       | 2          | 1        | 2026-05-12 09:00:00 | PENDING
...
```

#### 2. INNER JOIN users: `user_id` 기준으로 결합

`orders.user_id = users.user_id` 조건과 일치하는 행을 오른쪽에 붙인다.
일치하지 않는 행은 제외된다.

```
orders + users
order_id | user_id | product_id | quantity | status | u.name
---------|---------|------------|----------|--------|-------
42       | 3       | 7          | 2        | PAID   | 홍길동
1        | 5       | 2          | 1        |PENDING | 김철수
...
```

#### 3. INNER JOIN products: `product_id` 기준으로 결합

`orders.product_id = products.product_id` 조건과 일치하는 행을 오른쪽에 추가로 붙인다.

```
orders + users + products
order_id | user_id | product_id | quantity | u.name | p.name
---------|---------|------------|----------|--------|-------
42       | 3       | 7          | 2        | 홍길동  | 노트북
1        | 5       | 2          | 1        | 김철수  | 마우스
...
```

#### 4. WHERE: 조건 필터링

`WHERE o.order_id = 42`로 필요한 행만 남긴다.

```
order_id | user_id | product_id | quantity | u.name | p.name
---------|---------|------------|----------|--------|-------
42       | 3       | 7          | 2        | 홍길동  | 노트북
```

#### 5. SELECT: 필요한 컬럼만 추출

```
order_id | user_name | product_name | quantity | order_date          | status
---------|-----------|--------------|----------|---------------------|-------
42       | 홍길동     | 노트북        | 2        | 2026-05-13 10:00:00 | PAID
```

### 실제 실행 순서 (참고)

옵티마이저는 성능을 위해 `WHERE`를 `JOIN` 이전에 먼저 적용하는 최적화를 수행한다.
`WHERE o.order_id = ?`는 `orders` 테이블만 참조하므로 JOIN 전에 적용이 가능하다.
JOIN 후 필터링하면 불필요하게 많은 행을 결합한 뒤 버리는 낭비가 생기기 때문이다.

```
FROM → WHERE(orders 필터링) → JOIN users → JOIN products → SELECT
```




---

## SQL 실행 순서에 따른 테이블 구조 변화

### 논리적 실행 순서

SQL 표준이 정의하는 처리 순서는 아래와 같다.

```
FROM → JOIN → WHERE → SELECT
```

#### 1. FROM: 기준 테이블 로드

```
orders
order_id | user_id | product_id | quantity | order_date          | status
---------|---------|------------|----------|---------------------|-------
42       | 3       | 7          | 2        | 2026-05-13 10:00:00 | PAID
1        | 5       | 2          | 1        | 2026-05-12 09:00:00 | PENDING
...
```

#### 2. INNER JOIN users: `user_id` 기준으로 결합

`orders.user_id = users.user_id` 조건과 일치하는 행을 오른쪽에 붙인다.
일치하지 않는 행은 제외된다.

```
orders + users
order_id | user_id | product_id | quantity | status | u.name
---------|---------|------------|----------|--------|-------
42       | 3       | 7          | 2        | PAID   | 홍길동
1        | 5       | 2          | 1        |PENDING | 김철수
...
```

#### 3. INNER JOIN products: `product_id` 기준으로 결합

`orders.product_id = products.product_id` 조건과 일치하는 행을 오른쪽에 추가로 붙인다.

```
orders + users + products
order_id | user_id | product_id | quantity | u.name | p.name
---------|---------|------------|----------|--------|-------
42       | 3       | 7          | 2        | 홍길동  | 노트북
1        | 5       | 2          | 1        | 김철수  | 마우스
...
```

#### 4. WHERE: 조건 필터링

`WHERE o.order_id = 42`로 필요한 행만 남긴다.

```
order_id | user_id | product_id | quantity | u.name | p.name
---------|---------|------------|----------|--------|-------
42       | 3       | 7          | 2        | 홍길동  | 노트북
```

#### 5. SELECT: 필요한 컬럼만 추출

```
order_id | user_name | product_name | quantity | order_date          | status
---------|-----------|--------------|----------|---------------------|-------
42       | 홍길동     | 노트북        | 2        | 2026-05-13 10:00:00 | PAID
```

### 실제 실행 순서 (참고)

옵티마이저는 성능을 위해 `WHERE`를 `JOIN` 이전에 먼저 적용하는 최적화를 수행한다.
`WHERE o.order_id = ?`는 `orders` 테이블만 참조하므로 JOIN 전에 적용이 가능하다.
JOIN 후 필터링하면 불필요하게 많은 행을 결합한 뒤 버리는 낭비가 생기기 때문이다.

```
FROM → WHERE(orders 필터링) → JOIN users → JOIN products → SELECT
```

---

## 테스트 전략

테스트를 3계층으로 나눠 각 계층의 책임만 검증한다.

* `OrderServiceTest`: 비즈니스 로직 (Mock, DB 없음)
* `OrderRepositoryTest`: SQL/RowMapper (H2 in-memory)
* `OrderIntegrationTest`: 전체 HTTP 흐름 (H2 in-memory, MockMvc)

### OrderServiceTest (단위 테스트)

비지니스 로직 입장에서는 단순 조회이므로 `Service`가 `Repository` 결과를 그대로 반환하는지 확인 
```java
@ExtendWith(MockitoExtension.class)  
class OrderServiceTest {  
  
    @Mock  
    OrderRepository orderRepository;  
  
    @Mock  
    ProductRepository productRepository;  
  
    @InjectMocks  
    OrderService orderService;  
  
    @Test  
    void 주문_상세_조회시_사용자명과_상품명이_포함된_응답을_반환한다() {  
        // Given: findDetailById(1L) 호출 시 반환할 값을 직접 지정 (DB 없이 동작)  
        OrderDetailResponse detail = new OrderDetailResponse(1L, "테스터", "테스트상품", 2, LocalDateTime.now(), "PENDING");  
        given(orderRepository.findDetailById(1L)).willReturn(Optional.of(detail)); // findDetailById(1L) 호춣시 반환값을 OrderDetailResponse으로 설정  
  
        // When  
        OrderDetailResponse response = orderService.getOrderDetail(1L);  
  
        // Then: Service가 Repository 결과를 그대로 반환하는지 확인  
        assertThat(response.orderId()).isEqualTo(1L);  
        assertThat(response.userName()).isEqualTo("테스터");  
        assertThat(response.productName()).isEqualTo("테스트상품");  
        assertThat(response.quantity()).isEqualTo(2);  
        assertThat(response.status()).isEqualTo("PENDING");  
    }
}
```


### OrderRepositoryTest 

JOIN 결과가 `OrderDetailResponse`에 올바르게 매핑되는지 확인

```java
@JdbcTest  
@ActiveProfiles("test") 
@Import(OrderRepository.class)  
class OrderRepositoryTest {  
  
    @Autowired  
    OrderRepository orderRepository;  
  
    @Autowired  
    JdbcTemplate jdbcTemplate;  
  
    private long userId;  
    private long productId;  
  
    // 모든 테스트에 공통으로 필요한 user, product만 삽입한다  
    // order는 INNER JOIN 조회 테스트에서만 필요하므로 헬퍼 메서드로 분리해 해당 테스트에서 직접 생성한다  
    @BeforeEach  
    void setUp() {  
        userId = insertUser("테스터", "repo_order_test@test.com");  
        productId = insertProduct("테스트상품", 10000, 100);  
    }  

    @Test  
    void INNER_JOIN으로_사용자명과_상품명을_함께_조회한다() {  
        // 이 테스트만 기존 주문 데이터가 필요하므로 여기서 직접 생성한다  
        long orderId = insertOrder(userId, productId);  
  
        Optional<OrderDetailResponse> result = orderRepository.findDetailById(orderId);  
  
        // JOIN 결과가 존재하는지 확인  
        assertThat(result).isPresent();  
        assertThat(result.get().orderId()).isEqualTo(orderId);  
        // users.name이 JOIN을 통해 올바르게 매핑되었는지 확인  
        assertThat(result.get().userName()).isEqualTo("테스터");  
        // products.name이 JOIN을 통해 올바르게 매핑되었는지 확인  
        assertThat(result.get().productName()).isEqualTo("테스트상품");  
        assertThat(result.get().quantity()).isEqualTo(2);  
        assertThat(result.get().status()).isEqualTo("PENDING");  
        // order_date는 DB의 DEFAULT CURRENT_TIMESTAMP로 자동 설정되므로 null이 아님을 확인  
        assertThat(result.get().orderDate()).isNotNull();  
    }
}
```


### OrderIntegrationTest (통합 테스트)

GET 요청 후 DB JOIN 연산 결과 응답 필드 검증

```java
@SpringBootTest  
@AutoConfigureMockMvc  
@ActiveProfiles("test")
@Transactional  
class OrderIntegrationTest {  
  
    @Autowired  
    MockMvc mockMvc;  
  
    @Autowired  
    JdbcTemplate jdbcTemplate;  
  
    private long userId;  
    private long productId;  
  
    @BeforeEach  
    void setUp() {  
        userId = insertUser("테스터", "order_test@test.com");  
        productId = insertProduct("테스트상품", 10000, 100);  
    }  
  
    @Test  
    void 주문_상세조회시_사용자명과_상품명을_반환한다() throws Exception {  
        // 이 테스트만 기존 주문 데이터가 필요하므로 여기서 직접 생성한다  
        long orderId = insertOrder(userId, productId);  
  
        // GET /api/orders/{id}: INNER JOIN 쿼리로 orders, users, products를 조인한 결과를 검증  
        // userId, productId가 아닌 실제 이름(userName, productName)이 응답에 포함되는지 확인  
        mockMvc.perform(get("/api/orders/" + orderId))  
                .andExpect(status().isOk())  
                .andExpect(jsonPath("$.orderId").value(orderId))  
                .andExpect(jsonPath("$.userName").value("테스터"))       // users.name JOIN 결과  
                .andExpect(jsonPath("$.productName").value("테스트상품")) // products.name JOIN 결과  
                .andExpect(jsonPath("$.quantity").value(2))  
                .andExpect(jsonPath("$.status").value("PENDING"));  
    }  
  
    @Test  
    void 존재하지_않는_주문_상세조회시_400을_반환한다() throws Exception {  
        // 존재하지 않는 ID → Service에서 IllegalArgumentException → ExceptionHandler가 400 응답  
        mockMvc.perform(get("/api/orders/999999"))  
                .andExpect(status().isBadRequest())  
                .andExpect(jsonPath("$.error").exists());  
    }
}
```
