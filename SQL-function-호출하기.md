### SQL function
- JPA와 같이 Dialect에 등록된 내용만 호출할 수 있음
- ANSI 표준 함수들은 QueryDSL이 상당부분 내장하고 있음
  - e.g. `lower()`, `upper()` ...

<br>

### 예시

```java
String result = queryFactory
        .select(
                Expressions.stringTemplate(
                        "function('replace', {0}, {1}, {2})",
                        member.username,
                        "member",
                        "M"))
        .from(member)
        .fetchFirst();
```
- 회원 username에서 "member"를 "M"으로 변경

<br>

```java
List<String> result = queryFactory
        .select(member.username)
        .from(member)
        .where(member.username.eq(
                Expressions.stringTemplate(
                        "function('lower', {0})", member.username)))
        .fetch();
```
- 회원 username을 소문자로 변경해서 비교하기
- 이 때 `lower` 같은 ANSI 표준 함수는 다음과 같이 사용 가능

```java
.where(member.username.eq(member.username.lower()))
```