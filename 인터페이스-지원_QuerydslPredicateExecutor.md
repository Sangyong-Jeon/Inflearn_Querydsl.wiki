### 🚀 QuerydslPredicateExecutor
- 스프링 데이터에서 제공하는 기능
- 제약이 커서 복잡한 실무 환경에서 사용하기에는 부족한 점이 많음
  - 조인 X (묵시적 조인은 가능하지만 left join 불가능)
  - 클라이언트가 Querydsl에 의존해야 함
    - 서비스 클래스가 Querydsl이라는 구현 기술에 의존해야 함

<br>

### 🚀 사용 방법
```java
public interface MemberRepository extends JpaRepository<Member, Long>, QuerydslPredicateExecutor<Member> {};
```
- `QuerydslPredicateExecutor`를 상속받음

```java
Iterable result = memberRepository.findAll(
        member.age.between(10, 40)
            .and(member.username.eq("member1")));
```
- `Iterable`에서 꺼내서 사용하면 됨