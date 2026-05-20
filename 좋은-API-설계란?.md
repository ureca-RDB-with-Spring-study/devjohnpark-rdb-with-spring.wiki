## 1. 과연 좋은 API란 어떻게 정의할까?

좋은 인터페이스의 정의는 애플리케이션 간의 인터페이스와 프로그래밍 언어의 인터페이스가 동일하다고 생각한다.

결국, 좋은 API(Application Programming Interface) 설계는 간단하게 말하면, **사용하기 쉽고**, **예측 가능**하며, **변경에 용이**한 인터페이스를 만드는 것이다.

### 좋은 인터페이스란?

* 정의한 인터페이스를 보고 **어떤 동작을 하는지** 한눈에 예측가능해야한다.
* 인터페이스의 **사용(구현과 호출)** 하기 쉬워야한다.
* "**자주 바뀔 것**"과 "**오래 유지될 것**"을 잘 구분해서 **적절히 변경에 용이**하도록한다.
	* 공통 동작("무엇을 하는가") 만 정의하고, 내부 구현 동작("어떻게 하는가")는 숨겨서 구현이 아닌 추상에 의존하게한다.
	* 내부 구현이 바뀌어도 사용자 코드가 덜 깨지져야하고 새 기능을 추가해도 기존 개념이 무너지면 안된다.
	* 단, 변경에 너무 집착하면 인터페이스가 과하게 추상적이거나 무거워질수있다.

### REST API란?

REST(Representational State Transfer)는 실제 DB 데이터를 직접 드러내지 않고 서버의 자원을 URI(`/api/users/1`)로 식별하고 HTTP 메서드로 행위를 표현하며, 그 자원의 상태(State)를 JSON, XML 등으로 표현(Representational)해서 클라이언트와 주고받는(Tranfer) 아키텍처 스타일이다.
```bash
// 요청
PATCH /api/users/1
Content-Type: application/json

{
  "age": 31
}

// 응답 
{
  "id": 1,
  "name": "홍길동",
  "age": 31
}
```


---
## 2. 좋은 API를 만들기 위한 방안

#### 1. 일관성 (Consistency)

같은 규칙을 전체 API에 일관되게 적용해야 한다. URL 패턴, 응답 구조, 에러 포맷, 명명 규칙 모두 통일해야한다. 이로써 어떤 동작을 하는지 예측하고 사용하기 쉬워진다.

```
// 나쁜 예: 일관성 없음
GET /api/getUser/{id}
POST /api/users/create
DELETE /api/user/{userId}/remove

// 좋은 예: 일관된 패턴
GET    /api/users/{id}
POST   /api/users
DELETE /api/users/{id}
```

### 2. 리소스 중심 설계

REST API라면 동사가 아닌 명사로 리소스를 표현하고 HTTP 메서드로 행위를 나타내서 명확성과 확장성을 확보한다.
```
// 나쁜 예: 동사 기반
POST /api/createOrder
POST /api/cancelOrder/{id}

// 좋은 예: 리소스 + HTTP 메서드
POST   /api/orders          // 생성
GET    /api/orders/{id}     // 조회
PATCH  /api/orders/{id}     // 부분 수정
DELETE /api/orders/{id}     // 삭제
```

상태 변경처럼 단순 CRUD로 표현하기 어려운 경우 하위 리소스나 액션을 활용할수있다. **다만, 가능하면 액션 URI는 최소화하고  상태 변경이나 하위 리소스로 표현하는 것이 좋다.**

* 액션 활용
```
POST /api/orders/{id}/cancel       // 주문 취소
POST /api/orders/{id}/payments     // 결제 진행
```

* 상태 변경이나 하위 리소스로 표현
```
// 주문 취소
PATCH /api/orders/{id}
{
  "status": "CANCELLED"
}
```


### 3. 적절한 HTTP 상태 코드 사용

응답 코드만으로도 결과를 짐작할 수 있어야 한다. 

**주요 코드**: 200(성공), 201(생성됨), 204(성공-본문없음), 400(잘못된 요청), 401(인증 필요), 403(권한 없음), 404(없음), 409(충돌), 500(서버 오류)

## 4. 명확하고 일관된 응답 구조

성공이든 실패든 **예측 가능한 형태**로 응답해야 클라이언트가 처리하기 쉽다.

```java
// 성공 응답
public class ApiResponse<T> {
    private boolean success;
    private T data;
    private String message;
}

// 에러 응답
public class ErrorResponse {
    private String code;        // "ORDER_NOT_FOUND": Order 도메인 상태 코드 저장
    private String message;     // "주문을 찾을 수 없습니다"
    private List<FieldError> errors;  // 검증 오류 상세
}
```

에러 코드는 **HTTP 상태 코드와 별개**로 **도메인 단위의 식별자**를 함께 제공하면 클라이언트가 분기 처리하기 좋다.

### 5. 버전 관리

외부에 공개되거나 여러 클라이언트가 의존하는 API라면 breaking change에 대비해 버전 전략을 미리 정해두는 것이 좋다.

API는 한번 공개되면 쉽게 바꿀 수 없다. **처음부터 버전을 분리해두면 호환성을 유지**하면서 발전시킬 수 있다. 클라이언트는 URL에 변수로 버전만 앞에 붙이거나 헤더에 실어서 공통 적용하면된다.
```
// URL 경로 방식 (가장 흔함)
/api/v1/orders
/api/v2/orders

// 헤더 방식
Accept: application/vnd.company.v1+json
```

### 6. 페이지네이션, 필터링, 정렬

목록 조회 API는 데이터 양이 많아질 것을 고려해 처음부터 페이지네이션을 적용해야한다.
```http
GET /api/orders?page=0&size=20&sort=createdAt,desc&status=PAID
```

```java

// 응답
public class PageResponse<T> {
    private List<T> content;
    private int page;
    private int size;
    private long totalElements;
    private int totalPages;
}
```

커서 기반 페이지네이션(`?cursor=xxx&size=20`)은 대용량 데이터나 무한 스크롤에 더 적합하다.

### 7. 적절한 추상화 수준

API는 내부 구현이 아닌 **클라이언트의 사용 관점에서 설계**해야한다. DB 테이블 구조를 그대로 노출하면 내부 변경이 곧 API 변경이되므로 **DTO를 별도로 두어 도메인 모델과의 분리**하는 것이 좋다. 그렇기에 Entity와 DTO 객체를 따로 두어야한다.

```java
// 도메인 엔티티를 그대로 반환하는 것은 피함
@GetMapping("/{id}")
public OrderResponse getOrder(@PathVariable Long id) {
	// Order는 Entity
    Order order = orderService.findById(id);
    return OrderResponse.from(order);  // DTO로 변환
}
```

### 8. 명확한 입력 검증

잘못된 요청은 빠르게 거부하고 무엇이 잘못됐는지 구체적으로 알려줘야한다. Hibernate Validator에서 제공하는 Bean Validation를 사용해서 어떤 필드가 어떤 제약을 위반했는지 감지하고, 컨트롤러/예외 핸들러에서 그 정보를 꺼내 응답으로 가공하면 편리하다.

* 스프링 애플리케이션 코드
```java
// Request DTO
public class CreateOrderRequest {

    @NotNull(message = "memberId는 필수입니다")
    private Long memberId;

    @NotEmpty(message = "items는 필수입니다")
    @Size(max = 100, message = "items는 100개 이하여야 합니다")
    @Valid  // 중첩 객체도 검증
    private List<OrderItemRequest> items;

    @Min(value = 0, message = "usedPoints는 0 이상이어야 합니다")
    private int usedPoints;
}

public class OrderItemRequest {

    @NotNull(message = "productId는 필수입니다")
    private Long productId;

    @Min(value = 1, message = "수량은 1 이상이어야 합니다")
    private int quantity;
}

// Response DTO
public class ErrorResponse {
    private String code;
    private String message;
    private List<FieldError> errors;
}

public class FieldError {
    private String field;
    private String message;
}


// Controller
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    @PostMapping
    public ResponseEntity<ApiResponse<Void>> createOrder(
            @RequestBody @Valid CreateOrderRequest request) {  // @Valid 필수
        orderService.create(request);
        return ResponseEntity.status(201)
                .body(new ApiResponse<>(true, null, "주문이 생성되었습니다"));
    }
}

// 검증 실패 시 응답 변환 핸들러
@RestControllerAdvice
public class GlobalExceptionHandler {

    // Bean Validation 실패 시 자동으로 여기로 옴
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(
            MethodArgumentNotValidException e) {

        List<FieldError> errors = e.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(error -> new FieldError(
                        error.getField(),         // "memberId"
                        error.getDefaultMessage() // "memberId는 필수입니다"
                ))
                .toList();

        ErrorResponse response = new ErrorResponse(
                "VALIDATION_ERROR",
                "입력값이 올바르지 않습니다",
                errors
        );

        return ResponseEntity.badRequest().body(response);
    }
}
```


* 검증 실패 시 응답
```json
{
  "code": "VALIDATION_ERROR",
  "message": "입력값이 올바르지 않습니다",
  "errors": [
    { "field": "memberId", "message": "memberId는 필수입니다" },
    { "field": "items[0].quantity", "message": "수량은 1 이상이어야 합니다" }
  ]
}
```

### 9. 멱등성 보장

**정의**: 동일한 요청이 여러 번 도달할 수 있는 모든 상황에서도 결과가 같아야한다. 
**동일 요청 재시도 가능성의 예**: 네트워크 실패로 인한 재시도, 사용자의 중복 클릭 등
**네트워크 실패로 인한 재시도 시나리오**: 두 번째 호출 후의 서버 상태는 첫 번째 호출 후의 상태와 완전히 동일해야함
1. 클라이언트 → [PUT /users/5] → 서버 (처리 성공)
2. 클라이언트 ← [응답 유실] ← 서버
3. 클라이언트: "응답 안 왔네? 다시 보내자"
4. 클라이언트 → [PUT /users/5] → 서버 (데이터 전체 교체이므로 처리 후 첫번째와 동일)

HTTP 명세(RFC 9110)에서 각 메서드의 멱등성을 정의하고있다. 

- **Safe (안전)**: 서버 상태를 변경하지 않음 (읽기 전용)
- **Idempotent (멱등)**: 여러 번 호출해도 결과가 같음

| 메서드     | Safe | Idempotent |
| ------- | ---- | ---------- |
| GET     | O    | O          |
| HEAD    | O    | O          |
| OPTIONS | O    | O          |
| PUT     | X    | O          |
| DELETE  | X    | O          |
| POST    | X    | X          |
| PATCH   | X    | X          |

Safe한 메서드 `GET`, `HEAD`, `OPTIONS`는 상태를 바꾸지않아서 자동으로 멱등(Idempotent)하다. 반대로 `PUT`, `DELETE`는 상태를 바꾸지만 여러번 호출해도 리소스에 대한 결과는 달라지지않아서 멱등하다. `POST`, `PATCH`는 상태를 바꾸지만 개발자가 선택적으로 멱등성을 보장할지 판단해서 구현해야한다. 따라서 멱등성 보장이 필요하면 개발자가 선택적으로 구현한다. (예를 들어, [멱등성을 보장하기 위해 `POST` 요청에서 결제, 송금 등 중복 실행이 위험한 작업은  `Idempotency-Key` 헤더로 해결](https://docs.tosspayments.com/blog/what-is-idempotency)하는 방법이 있다.)

- **POST**: "컬렉션에 새 리소스 추가"란 의미이며, 호출할 때마다 새 리소스가 생기기 때문에 **비멱등**
- **PATCH**: "부분 변경"란 의미이며, 변경할때 부분 대체/누적 될수있으므로 멱등할 수도 아닐수도있기 때문에 **비멱등**
- **PUT**: "이 상태로 대체"란 의미이며, 전체 교체이므로 자연스럽게 **멱등**
- **DELETE**: "이 리소스 없는 상태로"란 의미이며, 반복 삭제해도 결과는 변함없어서 자연스럽게 **멱등**
- **GET, HEAD, OPTIONS**: 상태를 바꾸지 않으므로 **멱등**을 보장해서 개발자가 고민할 필요없다. 

### 10. 좋은 문서화

API는 사용자가 있어야 의미가 있다. **Swagger/OpenAPI 같은 도구로 요청·응답 예시, 에러 케이스, 인증 방식을 문서화**하세요. 코드와 동기화되는 문서가 가장 좋다.

### 11. 보안 고려

인증(누구인지)과 인가(무엇을 할 수 있는지)를 분리하고, HTTPS는 기본이며, 민감한 정보를 URL이 아닌 본문이나 헤더에 담아야한다. Rate limiting으로 남용을 막는 것도 중요하다.

### 12. 하위 호환성

**이미 배포된 API를 변경할 때는 기존 클라이언트가 깨지지 않도록 해야한다. 필드 추가는 안전하지만 삭제, 이름 변경, 타입 변경은 위험하다.** 제거해야 한다면 `Deprecation` 헤더로 미리 알리고 충분한 유예 기간을 두는 것이 좋다.
