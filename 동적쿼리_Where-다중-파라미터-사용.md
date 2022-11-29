### 🚀 동적 쿼리를 해결하는 두가지 방식
- BooleanBuilder
- Where 다중 파라미터 사용

<br>

### 🚀 Where 다중 파라미터 사용
- `where` 조건에 `null` 값은 무시
- 메소드를 다른 쿼리에서 재활용 가능
- 쿼리 자체의 가독성 높아짐

<br>

### 🚀 예시

```java
@Test
public void dynamic_WhereParam() {
    String usernameParam = "member1";
    Integer ageParam = 10;

    List<Member> result = searchMember2(usernameParam, ageParam);
    assertThat(result.size()).isEqualTo(1);
}

private List<Member> searchMember2(String usernameCond, Integer ageCond) {
    return queryFactory
            .selectFrom(member)
            .where(usernameEq(usernameCond), ageEq(ageCond))
            .fetch();
}

private BooleanExpression usernameEq(String usernameCond) {
    return usernameCond != null ? member.username.eq(usernameCond) : null;
}

private BooleanExpression ageEq(Integer ageCond) {
    return ageCond != null ? member.age.eq(ageCond) : null;
}
```

<br>

위 예시에서 `usernameEq()` 이랑 `ageEq()` 메소드들을 조합할 수 있음

```java
...

private List<Member> searchMember2(String usernameCond, Integer ageCond) {
    return queryFactory
            .selectFrom(member)
            .where(allEq(usernameCond, ageCond))
            .fetch();
}

...

private BooleanExpression allEq(String usernameCond, Integer ageCond) {
    return usernameEq(usernameCond).and(ageEq(ageCond));
}
```
- 조합하여 사용할 때는 `null` 체크를 주의해서 처리해야함
- e.g. 위 조합 예시에서 `allEq()`에서 `usernameEq()`가 `null`이 들어가면 `IllegalArgumentException`가 발생하게 되므로 `null` 체크해야함

<br>

### 🚀 조합해서 사용할 때 null 처리하는 예시

```java
@Test
public void dynamicQuery() {
    String usernameParam = null;
    Integer ageParam = null;

    List<Member> result = queryFacotry
            .selectFrom(member)
            .where(usernameAndAgeEq(usernameParam, ageParam))
            .fetch();
}

private BooleanBuilder usernameAndAgeEq(String usernameCond, Integer ageCond) {
    return usernameEq(usernameCond).and(ageEq(ageCond));
}

private BooleanBuilder usernameEq(String usernameCond) {
    return nullSafeBuilder(() -> member.username.eq(usernameCond));
}

private BooleanBuilder ageEq(Integer ageCond) {
    return nullSafeBuilder(() -> member.age.eq(ageCond));
}

// 공통으로 사용할 수 있는 유틸리티 클래스로 뽑아서 사용하라는 의미로 static 메소드로 만듦
public static BooleanBuilder nullSafeBuilder(Supplier<BooleanExpression> f) {
    try {
        return new BooleanBuilder(f.get());
    } catch (IllegalArgumentException e) { // eq()에 null이 들어가면 해당 예외 호출하므로 예외처리
        return new BooleanBuilder();
    }
}
```