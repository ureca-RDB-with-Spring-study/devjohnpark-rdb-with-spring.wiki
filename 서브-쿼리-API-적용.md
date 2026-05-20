## 서브 쿼리 API 적용
### 가독성 (쿼리의 의도)을 위한 `EXISTS`로 서브 쿼리 활용

NOT EXISTS는 JOIN으로 대체하면 의도가 흐려진다.

* NOT EXISTS: 의도가 명확
```mysql
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.user_id)
```

* LEFT JOIN + IS NULL: 동일한 결과지만 "JOIN한 뒤 NULL 필터링"이라는 우회적 표현
```mysql
LEFT JOIN orders o ON u.user_id = o.user_id
  WHERE o.user_id IS NULL
```

### 비니지스 로직

```java
public class UserService {  
  
    private final UserRepository userRepository;  
  
    public UserService(UserRepository userRepository) {  
        this.userRepository = userRepository;  
    }  
  
    public List<UserResponse> getUsersWithNoOrders() {  
        return userRepository.findAllWithNoOrders().stream()  
                .map(UserResponse::from)  
                .toList();  
    }
}
```

### DB 접근 로직

```java
@Repository  
public class UserRepository {  
  
    private final JdbcTemplate jdbcTemplate;  
  
    public UserRepository(JdbcTemplate jdbcTemplate) {  
        this.jdbcTemplate = jdbcTemplate;  
    }  
  
    private static final RowMapper<User> ROW_MAPPER = (rs, rowNum) -> new User(  
            rs.getLong("user_id"),  
            rs.getString("name"),  
            rs.getString("email"),  
            rs.getString("password"),  
            rs.getString("address"),  
            rs.getDate("birth_date") != null ? rs.getDate("birth_date").toLocalDate() : null,  
            rs.getTimestamp("created_at") != null ? rs.getTimestamp("created_at").toLocalDateTime() : null  
    );  
  
    public List<User> findAllWithNoOrders() {  
        String sql = """  
                SELECT user_id, name, email, password, address, birth_date, created_at  
                FROM users u  
                WHERE NOT EXISTS (  
                    SELECT 1 FROM orders o WHERE o.user_id = u.user_id  
                )  
                """;  
        return jdbcTemplate.query(sql, ROW_MAPPER);  
    }  

}
```

---










----

  -- NOT EXISTS: 의도가 명확
  WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.user_id)

  -- LEFT JOIN + IS NULL: 동일한 결과지만 "JOIN한 뒤 NULL 필터링"이라는 우회적 표현
  LEFT JOIN orders o ON u.user_id = o.user_id
  WHERE o.user_id IS NULL

  NOT EXISTS는 "이 유저와 연결된 행이 존재하는가?" 라는 질문을 SQL 구조 자체로 표현해요. 서브쿼리가 수단이 아니라 의미 그 자체입니다.

  ---
  또 하나: 상관 서브쿼리(Correlated Subquery)

  WHERE NOT EXISTS (
      SELECT 1 FROM orders o WHERE o.user_id = u.user_id
      --                                       ^^^^^^^^
      --                           외부 쿼리의 u를 참조
  )

  외부 쿼리의 각 행(u)마다 서브쿼리가 독립적으로 평가돼요. 이게 상관 서브쿼리의 핵심 개념이고, 나머지 후보들은 외부 쿼리와 무관하게 한 번만 실행되는 경우가 많아요.

  ---
  요약: NOT EXISTS는 "관계의 부재"라는 개념을 JOIN 없이 가장 직접적으로 표현하는 유일한 방법이고, 상관 서브쿼리의 동작 방식도 함께 학습할 수 있어서 서브쿼리 연습으로 가장 적합해요.