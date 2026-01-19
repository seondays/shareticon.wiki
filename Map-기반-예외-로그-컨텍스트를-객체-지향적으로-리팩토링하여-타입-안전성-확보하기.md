## 1. 기존 코드 상황

프로젝트의 로깅 시스템을 구축하면서 예외 로그가 구체적으로 어떠한 맥락에서 발생했는지를 파악하기 위해 각 로그 별로 컨텍스트를 포함하는 방식을 고안하게 되었다.

가장 처음 생각한 구현 아이디어는 `Map` 자료구조를 통해 필요한 값들을 저장하는 것이었고 따라서 다음과 같은 코드로 시작했다.
### 부모
```
public class BusinessException extends RuntimeException {
    private final HttpStatus status;
    private final Map<String, Object> context;
}
```
### 자식 (구체 예외 클래스)
```
public class VoucherNotFoundException extends BusinessException {

    private VoucherNotFoundException(Map<String, Object> context) {
        super("해당 쿠폰을 찾을 수 없습니다", HttpStatus.NOT_FOUND, context);
    }

    public static VoucherNotFoundException of(Long voucherId) {
        return new VoucherNotFoundException(Map.of("voucherId", voucherId));
    }
}
```
그리고 해당 코드를 통해 결과적으로 다음과 같이 컨텍스트를 포함한 로그 Message를 남길 수 있었다.

<img width="961" height="30" alt="스크린샷 2026-01-19 오후 1 35 31" src="https://github.com/user-attachments/assets/29e9d4a8-037d-456c-a898-4ea96d4c34f0" />

## 2. 문제 상황

그런데 위 변경사항을 모든 예외에 적용하고 검토하는 과정에서 `Map` 컨텍스트 저장방식의 문제점을 느끼게 되었다.

- 예외 발생에 필요한 데이터 파악의 어려움
    - 예외를 던지는 쪽에서 어떤 키값에 어떤 데이터를 넣어야 하는지 알 수 없음
    - 결국 IDE의 도움을 받지 못하고, 매번 해당 예외 클래스의 내부 코드를 직접 열어봐야 하는 비효율 발생

- 타입 안전성 부재
    - 키 이름이 문자열에 의존하다 보니 오타가 발생해도 컴파일 시점에 검증 불가 
    - 값이 `Object` 타입이라, 잘못된 타입의 데이터가 들어가더라도 런타임 전까지 문제 인지 불가

- 일하지 않는 객체 & 효율적이지 않은 객체
    - 예외 클래스가 스스로 필요 데이터를 관리하지 못함
    - 예외에 컨텍스트가 필요 없더라도, 빈 Map 객체를 지니고 있어야 함

&rarr; 결과적으로 타입 안정성의 부재로 런타임 에러 위험성이 생기며, 개발이 불편해지는 문제 발생

## 3. 코드 설계 변경
결국 로그 시스템이 컨텍스트 정보를 소비하기 위해서는 `Map` 구조가 필요하다. 하지만 그것이 개발자가 직접 `Map`을 만들어야만 한다는 의미는 아니다. 따라서 데이터를 주입받는 방식(Input)과 데이터를 `Map`으로 변환하는 방식(Output)의 책임을 분리하여, 타입 안전성과 유연성을 모두 확보하고자 했다.

### 1️⃣ 입력 방식의 변화
- 개발자가 `Map`을 직접 조립하던 방식에서, 타입이 정의된 필드를 채우는 방식으로 변경

### 2️⃣ `Map`을 만드는 출력 역할의 분리
- 필드를 `Map`으로 변환하는 동작이 정의된 공통 인터페이스를 구현하여, 자신의 필드 데이터를 Map으로 변환하는 책임을 스스로 수행하도록 함
- 로그 시스템은 구체적인 예외 클래스의 내부 구현사항을 알 필요가 없음
- 단순히 `getLogContext()`를 통해 완성된 Map을 받아 사용하면 됨

## 4. 코드 구현
### 1️⃣ 로그 컨텍스트 인터페이스 정의
```
// 로그에 남길 컨텍스트 정보를 Map으로 반환하는 책임만 부여
public interface ExceptionLogContextProvider {
    Map<String, Object> getLogContext();
}
```

### 2️⃣ 예외 클래스 리팩토링
#### AS-IS : Map 의존 방식
```
throw new CustomException(ErrorCode.NOT_FOUND, Map.of("couponId", id));
```

#### TO-BE : 생성자로 필드 주입 방식
```
@Getter
public class CouponNotFoundException extends BusinessException implements ExceptionLogContextProvider {
    private final Long couponId;
    private final Long userId;

    public CouponNotFoundException(Long couponId, Long userId) {
        super(ErrorCode.COUPON_NOT_FOUND);
        this.couponId = couponId;
        this.userId = userId;
    }

    @Override
    public Map<String, Object> getLogContext() {
        Map<String, Object> context = new HashMap<>();
        context.put("couponId", couponId);
        context.put("userId", userId);
        return context;
    }
}
```

### 3️⃣ 예외 핸들러
예외 핸들러는 더 이상 구체적인 예외 타입이나 내부 필드를 알 필요가 없고, 인터페이스를 통해 필요한 부분에서 일관된 방식으로 로그 컨텍스트를 사용할 수 있다.
```
@ExceptionHandler(BusinessException.class)
public ResponseEntity<ErrorResponse> handleBusinessException(BusinessException e) {
    Map<String, Object> context = e.getLogContext();
    log.error("Exception: {}, Context: {}", e.getMessage(), context, e);
    
    return ResponseEntity.status(e.getStatus()).body(new ErrorResponse(e));
}
```
## 5. 개선 결과
- 컴파일 타임 안전성 확보
    - 예외에 필요한 데이터를 필드로 명시하고 생성자로 주입하도록 변경
    - 필수 값 누락이나 잘못된 사용을 런타임이 아닌 컴파일 시점에 확인 가능
    - IDE 자동완성 및 타입 체크의 이점을 온전히 활용할 수 있게 됨

- 로그 컨텍스트 책임 명확화
    - 로그 시스템 연동을 위해 Map 구조는 유지 but `Map`을 직접 조립하는 책임은 외부가 아닌 예외 객체 내부로 이동
    - 예외를 던지는 쪽에서는 어떤 값이 필요한지만 신경 쓰면 되도록 단순화