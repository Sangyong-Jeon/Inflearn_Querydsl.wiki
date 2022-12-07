### QuerydslRepositorySupport
- Querydsl 라이브러리를 사용하여 리포지토리를 구현하기 위한 기본 클래스
- 따라서 이 클래스를 상속(extends)받으면 기본적인 Querydsl를 쉽게 구현함

### 장점
- `getQuerydsl().applyPagination()`으로 스프링 데이터가 제공하는 페이징을 Querydsl로 손쉽게 변환 가능
  - 하지만 Sort는 오류 발생
- `from()`으로 시작 가능
  - 최근에는 QueryFactory를 사용해서 `select()`로 시작하는 것이 더 명시적임
- EntityManager 제공

### 단점
- Querydsl 3.x 버전을 대상으로 만듦
- Querydsl 4.x에 나온 JPAQueryFactory로 시작할 수 없음
  - 따라서 select로 시작할 수 없고, from으로 시작해야 함
- QueryFactory를 제공하지 않음
- 스프링 데이터 Sort 기능이 정상 작동하지 않음

### 사용 예시
- `MemberRepositoryImpl`에 상속받음
```java
public class MemberRepositoryImpl extends QuerydslRepositorySupport implements MemberRepositoryCustom {
    ...
}
```

- EntityManager 꺼내는 법
```java
EntityManager em = getEntityManager();
```

- 기존에 만들어둔 페이징네이션이 적용된 searchPageSimple
```java
@Override
public Page<MemberTeamDto> searchPageSimple(MemberSearchCondition condition, Pageable pageable) {
    QueryResults<MemberTeamDto> results = queryFactory
            .select(new QMemberTeamDto(
                    member.id,
                    member.username,
                    member.age,
                    team.id,
                    team.name))
            .from(member)
            .leftJoin(member.team, team)
            .where(
                    usernameEq(condition.getUsername()),
                    teamNameEq(condition.getTeamName()),
                    ageGoe(condition.getAgeGoe()),
                    ageLoe(condition.getAgeLoe()))
            .offset(pageable.getOffset())
            .limit(pageable.getPageSize())
            .fetchResults();

    List<MemberTeamDto> content = results.getResults();
    long total = results.getTotal();

    return new PageImpl<>(content, pageable, total);
}
```

- 변경된 searchPageSimple
  - 변경전과 달리 `offset()`과 `limit()`을 사용하지 않고 Querydsl로 편리하게 변환 가능
  - 하지만 메서드 체인이 끊어지는 단점과 또 다른 작업을 해야하므로 코드 길이는 똑같음
```java
public Page<MemberTeamDto> searchPageSimple2(MemberSearchCondition condition, Pageable pageable) {
    JPQLQuery<MemberTeamDto> jpaQuery = from(member)
            .leftJoin(member.team, team)
            .where(
                    usernameEq(condition.getUsername()),
                    teamNameEq(condition.getTeamName()),
                    ageGoe(condition.getAgeGoe()),
                    ageLoe(condition.getAgeLoe()))
            .select(new QMemberTeamDto(
                    member.id,
                    member.username,
                    member.age,
                    team.id,
                    team.name));

    JPQLQuery<MemberTeamDto> query = getQuerydsl().applyPagination(pageable, jpaQuery);
    QueryResults<MemberTeamDto> results = query.fetchResults();

    List<MemberTeamDto> content = results.getResults();
    long total = results.getTotal();

    return new PageImpl<>(content, pageable, total);
}
```
