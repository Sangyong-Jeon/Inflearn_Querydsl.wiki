### 동적 쿼리를 해결하는 두가지 방식
- BooleanBuilder
- Where 다중 파라미터 사용

<br>

### BooleanBuilder 사용

```java
@Test
public void dynamicQuery_BooleanBuilder() {
    String username = "member1";
    Integer age = 10;

    List<Member> result = searchMember1(username, age);
    assertThat(result.size()).isEqualTo(1);
}

private List<Member> searchMember1(String username, Integer age) {
    BooleanBuilder builder = new BooleanBuilder();
    if(username != null) {
        builder.and(member.username.eq(username));
    }

    if(age != null) {
        builder.and(member.age.eq(age));
    }

    return queryFactory
            .selectFrom(member)
            .where(builder)
            .fetch();
}
```
- member1이고 나이가 10인 회원을 찾는 코드
- builder에 null이 아니면 조건을 추가하고, null이면 조건을 추가하지 않음
- 다음과 같이 미리 조건을 넣어서 초기화할 수 있지만, 이 경우 해당 조건이 null이 아닌것을 미리 검증해야함
```java
Builder builder = new Builder(member.username.eq(username));
```