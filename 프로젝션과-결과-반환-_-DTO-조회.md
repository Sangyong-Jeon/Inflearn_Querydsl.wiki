# 순수 JPA에서 DTO 조회

### `MemberDto`

```java
@Data
@NoArgsConstructor
public class MemberDto {

    private String username;
    private int age;

    public MemberDto(String username, int age) {
        this.username = username;
        this.age = age;
    }
}
```

### 순수 JPA에서 DTO 조회
```java
List<MemberDto> result = em.createQuery(
            "select new study.querydsl.dto.MemberDto(m.username, m.age) " +
            "from Member m", MemberDto.class)
        .getResultList();
```

- 순수 JPA에서 DTO 조회할 때는 `new` 명령어를 사용해야 함
- DTO의 package 이름을 다 적어줘야해서 지저분함
- 생성자 방식만 지원

<br>

# Querydsl 빈 생성 (Bean population)

- 결과를 DTO 반환할 때 사용함
- 다음 3가지 방법 지원
  - 프로퍼티 접근
  - 필드 직접 접근
  - 생성자 사용

### 프로퍼티 접근 - `Setter`

```java
List<MemberDto> result = queryFactory
        .select(Projections.bean(MemberDto.class,
                member.username,
                member.age))
        .from(member)
        .fetch();
```

### 필드 직접 접근

```java
// getter, setter 없이 바로 필드에 값이 들어감
List<MemberDto> result = queryFactory
        .select(Projections.fields(MemberDto.class,
                member.username,
                member.age))
        .from(member)
        .fetch();
```

### 생성자 사용

```java
List<MemberDto> result = queryFactory
        .select(Projections.constructor(MemberDto.class,
                member.username,
                member.age))
        .from(member)
        .fetch();
```

### 별칭이 다를 때
- `UserDto` 생성
  - member의 필드명은 `username`이지만 UserDto의 필드명은 `name`으로 다름
```java
@Data
@NoArgsConstructor
public class UserDto {

    private String name;
    private int age;

    public UserDto(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

```java
QMember member = new Qmember("memberSub");

List<UserDto> result = queryFactory
        .select(Projections.fields(UserDto.class,
                member.username.as("name"),

                ExpressionUtils.as(
                        JPAExpressions
                                .select(memberSub.age.max())
                                .from(memberSub), "age")
        ))
        .from(member)
        .fetch();
```
위 쿼리는 member의 username을 "name" 별칭 적용하였고, "age" 별칭에는 서브쿼리로 member에서 age가 가장 높은 수를 적용함
- 프로퍼티 또는 필드 접근 생성 방식에서 이름이 다를 때 해결 방안
- `ExpressionUtils.as(source, alias)` : 필드 또는 서브쿼리에 별칭 적용
- `username.as("memberName")` : 필드에 별칭 적용