DTO 생성자 파라미터에 엔티티를 넣은 방식은 문제가 되지 않습니다.

이후 확장성, 변동성을 생각했을 때도 간편합니다.

하지만 Repository에서 바로 조회하는 경우에 Entity 조회 후 DTO 생성자 파라미터로 DTO 변환하는 것은 select 낭비가 발생합니다.

예시는 다음과 같습니다.

### 1. 프로젝션 파라미터에 속성 넣기
```java
List<MemberDto> result = queryFactory
        .select(Projections.constructor(MemberDto.class,
                member.username,
                member.age))
        .from(member)
        .fetch();
```

### 2. 프로젝션 파라미터에 엔티티 넣기
```java
List<MemberDto> result = queryFactory
        .select(Projections.constructor(MemberDto.class,
                member))
        .from(member)
        .fetch();
```

- Entity 조회 후 DTO 변환하는 것은 문제가 되지 않는다. (DTO는 Entity 의존해도 설계상 문제 X)
- 하지만 Entity를 먼저 조회하지 않고, 바로 DTO 조회하는 경우에는 2번의 방법은 좋지 않음
- DTO로 직접 조회하는 이유는 Entity를 무시하고, 조회용 모델을 바로 만드는 것이 목표임. 따라서 번거롭게 Entity 만들 필요 X
- 또한 성능 차이도 발생함
  - 1번의 경우, SQL select 쿼리가 username, age 두 필드만 조회
  - 2번의 경우, SQL 쿼리가 member의 모든 필드 조회
  - 따라서 Repository 계층에서 DTO 바로 조회할 때는 Entity를 거치지 않는 것이 더 나은 방법

> Repository 계층에서 Entity 조회하고, 그 Entity를 어디선가 DTO로 변환할 때는 이미 Entity를 조회한 상황이기 때문에 이 경우에는 DTO 생성자 파라미터를 활용하는 방법도 괜찮음