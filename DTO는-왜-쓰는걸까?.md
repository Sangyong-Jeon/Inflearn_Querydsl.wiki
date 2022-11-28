### 🚀 DTO를 사용할 때 고민되는 점
- 어떤 곳은 username, age만 쓰고 어떤 곳은 username만 사용
- 하나의 Entity에서 여러개의 DTO 만들면 이름짓기 애매함

### Q. <br>
위 고민대로라면 여러개의 필드를 가진 DTO를 만들고 필요한 것만 넣고 나머진 null로 응답해도 될까?

### A. <br>
- 같은 필드인데 어떤 경우 null이고 어떤 경우 값이 있게되면 모호해져서 유지보수가 힘들어짐
- API 응답 스펙이 정해지면, 그 필드에 값은 항상 같은 원칙으로 반환되도록 명확하게 설계하는 것이 중요
- 여러개 클래스 만들더라도, 코드가 중복되는 것처럼 보일지라도, 명확한 것이 훨씬 더 나은 선택
- 다만, API 제공 시 모든 케이스에 대응해서 만들면 API 자체가 너무 많아짐
  - 따라서 null 값 대신에 실제 값을 채워서 반환하는 API를 제공하는 것이 좋음
  - e.g. `username`, `age` 둘 다 제공하는 공통 API 하나를 여러곳에서 사용하도록 제공
- 실무에서 API 설계 시 진짜 고민은 생각보다 너무 복잡하다는 것
  - 제공 단위를 크게 만들어서 모든 데이터를 다 반환하는 API 하나를 만들게되면 너무 공통화하기에 유지보수가 어렵고, 성능 이슈 발생
  - 반대로 너무 각각의 케이스에 대응하도록 만들면 API 자체가 많아져서 유지보수 어려움
  - 따라서 이 사이에서 적절한 단위로 API 설계 및 제공하는 것이 좋음
  - 선호하는 방법은 기본 공통 API 제공하고, 기본 공통 API로 해결안되는 특수한 경우에 한해서 별도 API 제공하는 방법을 선호함

<br>

### 🚀 어디서부터 어디까지 DTO 사용할 것인가?
OSIV 기능을 끄게되면 지연로딩(Lazy Loading)을 Controller에서 할 수 없다. 따라서 Service에서 Entity에 관한 것을 DTO로 변환하여 반환하는 것이 좋아보임.

> 시스템 규모와 아키텍처마다 DTO와 Entity를 어디까지 사용해야 효율적인지 다름.

<br>

### 🚀 Entity와 DTO 간 변환은 어떻게 할 것인가?
- Entity가 DTO를 바라보는 것은 좋지 않음
- DTO가 Entity를 바라보는 것은 문제 X

```java
public class MemberDto {
    private String username;
    private int age;
    ...

    // Entity -> Dto
    public static MemberDto of(Member member) {
        return new MemberDto(member.getUsername(), member.getAge());
    }

    // Dto -> Entity
    public Member toEntity() {
        return new Member(username, age);
    }
```

- `of()` 의 경우 호출될 때마다 인스턴스를 생성하지 않아도 되므로 `static` 메소드로 만듦
- `toEntity()` 의 경우 객체 자신의 값으로 Entity를 생성하므로 `static` 메소드가 아님
