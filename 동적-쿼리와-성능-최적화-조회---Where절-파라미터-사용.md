이것은 중급문법의 [동적쿼리-Where 다중 파라미터 사용](https://github.com/Sangyong-Jeon/Inflearn_Querydsl/wiki/동적쿼리_Where-다중-파라미터-사용)과 동일함

<br>

### 🚀 Where절에 파라미터를 사용한 예제
```java
public List<MemberTeamDto> search(MemberSearchCondition condition) {
    return queryFactory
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
            .fetch();
}

private BooleanExpression usernameEq(String username) {
    return hasText(username) ? member.username.eq(username) : null;
}

private BooleanExpression teamNameEq(String teamName) {
    return hasText(teamName) ? team.name.eq(teamName) : null;
}

private BooleanExpression ageGoe(Integer ageGoe) {
    return (ageGoe != null) ? member.age.goe(ageGoe) : null;
}

private BooleanExpression ageLoe(Integer ageLoe) {
    return (ageLoe != null) ? member.age.loe(ageLoe) : null;
}
```

<br>

### 🚀 Where절에 파라미터 방식을 사용하면 조건 재사용 가능
```java
public List<Member> searchMember(MemberSearchCondition condition) {
    return queryFactory
            .selectFrom(member)
            .leftJoin(member.team, team)
            .where(
                    usernameEq(condition.getUsername()),
                    teamNameEq(condition.getTeamName()),
                    ageGoe(condition.getAgeGoe()),
                    ageLoe(condition.getAgeLoe()))
            .fetch();
}
```
- 이런 식으로 아까와 달리 회원들을 조회하는 것이지만 조건 메서드는 재활용이 가능함
- 물론 Builder 방식도 메소드 추출하여 재활용하면 되지만, 이것에 비하면 조금 더 불편한 것은 있음
  - 여기에 관한 것은 [동적쿼리-Where 다중 파라미터 사용](https://github.com/Sangyong-Jeon/Inflearn_Querydsl/wiki/동적쿼리_Where-다중-파라미터-사용)에서 참고