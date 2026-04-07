## 1. 문제 상황
- 그룹 생성 시 초대코드 중복을 해결하기 위해 기존 반복문 로직을 `@Retryable`로 전환
- 기존 서비스 메서드에 바로 적용하자, `noRetryFor`에 지정한 예외(`UserNotFoundException`)가 호출부로 즉시 전파되지 않아 기존 테스트 깨짐

## 2. 책임 분리를 통한 Retry 범위 축소

기존 테스트가 깨지는 이유는 `noRetryFor`는 재시도만 건너뛸 뿐, 예외 처리를 위한 `@Recover` 메서드를 여전히 요구하기 때문.

이에 불필요한 Recover를 추가하는 대신, 재시도가 필요한 로직만 물리적으로 분리하여 프록시의 간섭 범위를 최소화했다.

→ Retry가 필요한 그룹 생성 로직만 `GroupFactory`로 분리하고, 유저 조회는 기존 `GroupService`에 남기기

#### GroupService - Retry 불필요한 로직
```java
public GroupResponse registerNewGroup(Long userId, CreateGroupRequest request) {
    User leaderUser = userRepository.findById(userId)
        .orElseThrow(UserNotFoundException::new);
    return groupFactory.createGroupWithRetry(leaderUser, request);
}
```

#### GroupFactory - Retry가 필요한 생성 로직만 담당
```java
@Retryable(
    retryFor = DataIntegrityViolationException.class,
    maxAttempts = 3,
    backoff = @Backoff(delay = 50, multiplier = 2)
)
public GroupResponse createGroupWithRetry(User leaderUser, CreateGroupRequest request) {
    String inviteCode = randomCodeFactory.createInviteCode();
    Group newGroup = Group.createNewGroup(leaderUser, inviteCode, request.title());
    groupRepository.save(newGroup);
}
```

이 과정에서 `@Transactional`을 어느 계층에 두어야 할지 직접 테스트를 통해 확인했다.

## 3. 트랜잭션 위치에 따른 동작 검증

### 1️⃣ `GroupService(caller 메서드)`에 @Transactional
- 1회 실패 후 2회차에 로직이 성공했음에도 최종적으로 `UnexpectedRollbackException`이 발생하며 실패
- 재시도는 3회 모두 실행되었지만, 성공하더라도 결과가 저장되지 않음

### 2️⃣ `GroupFactory(callee 메서드)`에 @Retryable과 함께 @Transactional
- 1회 실패 후 2회차에 정상적으로 데이터가 저장되어 원하는 대로 동작

## 4. 원인 : 프록시 실행 순서와 트랜잭션 시작 시점

이러한 동작 차이는 어느 시점에 트랜잭션 프록시가 개입하느냐에 따라 결정된다.
기본적으로 `@Retryable`은 `@Transactional`보다 우선순위가 높아 함께 사용할 경우 `@Retryable`이 바깥쪽 계층에 위치한다.

#### 1️⃣번 케이스
- Transactional 프록시가 Retryable 프록시보다 먼저 호출을 가로채어 트랜잭션 시작
- `Transaction { Retry { 로직 } }` 구조
- 리트라이가 발생해도 기존 트랜잭션의 롤백 마킹을 벗어날 수 없다.

#### 2️⃣번 케이스
- Retryable 프록시가 먼저 작동한 뒤, 그 내부에서 Transactional 프록시가 매 시도마다 실행된다.
- `Retry { Transaction { 로직 } }` 구조
- 매 재시도마다 독립적인 트랜잭션 경계가 생성된다.

즉, 트랜잭션의 시작점을 retry 안에 넣었기 때문에 각 재시도가 독립적인 원자성을 보장받을 수 있게 된 것이다.

## 5. 결과
- 책임 분리를 통해 불필요한 `@Recover` 구현 없이도 비즈니스 예외의 즉시 전파를 보장
- `@Retryable` 메서드에 `@Transactional`을 함께 선언하여, 재시도마다 독립된 트랜잭션이 보장되도록 구성