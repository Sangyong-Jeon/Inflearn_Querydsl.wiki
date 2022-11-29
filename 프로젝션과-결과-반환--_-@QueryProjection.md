### 🚀 QueryProjection
- 제일 깔끔한 해결책이지만 단점이 있는 방법
- 이전에 DTO 결과 반환에 쓰였던 프로젝션 생성자 방법은 타입에러와 필드 등 컴파일 때 못잡고, 런타임에 발생하게 됨
  - 즉, 실제 유저가 코드 실행하는 순간 문제를 찾을 수 있어서 안좋음
- 하지만 해당 방법은 컴파일 단계에서 찾을 수 있어서 안정적이고 편리함
- 단점
  - DTO까지 Q 파일 생성
  - DTO에 QueryDSL 어노테이션 유지
  - DTO는 QueryDSL에 의존적인 설계 (아키텍처 문제)
  - 추후 DB 구현 기술(하부 기술)이 바뀌면 해당 코드 다 변경해야함

<br>

### 🚀 Dto의 생성자에 `@QueryProjection` 넣기
- `MemberDto`
```java
@Data
@NoArgsConstructor
public class MemberDto {

    private String username;
    private int age;

    @QueryProjection // 이거 붙이고 compileQuerydsl하면 해당 DTO도 Q파일로 생성됨
    public MemberDto(String username, int age) {
        this.username = username;
        this.age = age;
    }

    public MemberDto(Member member) {
        this.username = member.getUsername();
        this.age = member.getAge();
    }
}
```
- 위 어노테이션 붙인 다음 gradle에서 compileQuerydsl를 컴파일하여 해당 DTO의 Q 파일을 생성함

<br>

### 🚀 사용예시
```java
List<MemberDto> result = queryFactory
        .select(new QMemberDto(member.username, member.age))
        .from(member)
        .fetch();
```
- 컴파일러로 타입 체크하여 가장 안전한 방법

<br>

### 🚀 결론
- DTO는 Repository에서 DTO 조회한 다음 Service, Controller에서 사용하기도 하고 API로 반환하기도 함.
- 일반적으로 여러 레이어에 돌아다니기 때문에, 이런 DTO가 QueryDSL에 의존적 설계가 되버린 것은 단점이다.
- 하지만 하부 기술이 바뀌지 않는다면 컴파일 단계에서 타입 에러를 찾을 수 있고, 매우 편리하게 코드 작성 가능함

<br>

### 🚀 중복제거 - `distinct`
```java
List<String> result = queryFactory
        .select(member.username).distinct()
        .from(member)
        .fetch();
```
- 중복제거하는 distinct는 JPQL의 distinct와 같음