- 스프링 데이터의 `Page` , `Pageable` 활용하여 다음 두 가지 방법을 알아본다
  - `searchPageSimple` : 전체 카운트를 한번에 조회하는 단순한 방법
  - `searchPageComplex` : 데이터 내용과 전체 카운트를 별도로 조회하는 방법

```java
public interface MemberRepositoryCustom {
    List<MemberTeamDto> search(MemberSearchCondition condition);
    Page<MemberTeamDto> searchPageSimple(MemberSearchCondition condition, Pageable pageable);
    Page<MemberTeamDto> searchPageComplex(MemberSearchCondition condition, Pageable pageable);
}
```

먼저 사용자 정의 리포지토리에 메소드를 정의하고 구현한다

<br>

### 🚀 전체 카운트를 한번에 조회하는 단순한 방법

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
- 단순한 페이징으로 `fetchResult()` 를 사용
  - 하지만 `fetchResult()`는 Deprecated되었으므로 [여기](https://github.com/Sangyong-Jeon/Inflearn_Querydsl/wiki/결과-조회)를 참고하여 변경하자
- Querydsl이 제공하는 `fetchResult()`를 사용하면 내용과 전체 카운트를 한번에 조회할 수 있다
  - 이 때 실제 DB 쿼리는 2번 호출됨
- `fetchResult()`는 카운트 쿼리 실행시 필요없는 `order by`는 제거해줌

<br>

### 🚀 데이터 내용과 전체 카운트를 별도로 조회하는 방법

```java
@Override
public Page<MemberTeamDto> searchPageComplex(MemberSearchCondition condition, Pageable pageable) {
    List<MemberTeamDto> content = queryFactory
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
            .fetch();

    long total = queryFactory
            .selectFrom(member)
            .leftJoin(member.team, team)
            .where(
                    usernameEq(condition.getUsername()),
                    teamNameEq(condition.getTeamName()),
                    ageGoe(condition.getAgeGoe()),
                    ageLoe(condition.getAgeLoe()))
            .fetchCount();

    return new PageImpl<>(content, pageable, total);
}
```
- 복잡한 페이징으로 데이터 조회 쿼리와 전체 카운트 쿼리를 분리함
- `fetchCount()` 또한 Deprecated되었으므로 [여기](https://github.com/Sangyong-Jeon/Inflearn_Querydsl/wiki/결과-조회)를 참고하자
- 전체 카운트를 조회하는 방법을 최적화 할 수 있으면 이렇게 분리하면 됨
  - e.g. 전체 카운트를 조회할 때 조인 쿼리를 줄일 수 있으면 상당한 효과가 있음
  - e.g. 전체 카운트를 조회하고 데이터가 없다면 조인 쿼리 실행하지 않는 것 등
- 코드를 리팩토링해서 내용 쿼리와 전체 카운트 쿼리를 가독성있게 메소드 추출하면 좋음

<br>

### 참고
- 무조건 최적화를 하는 것이 아니라, 상황에 맞게 작성하는 것이 중요함
- 페이징 데이터가 많지 않거나 중요하지 않다면 간단하게 만드는게 나음