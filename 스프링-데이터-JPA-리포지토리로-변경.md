[여기](https://github.com/Sangyong-Jeon/Inflearn_Querydsl/wiki/순수-JPA-리포지토리와-Querydsl)에서 순수 JPA Repository를 만들었는데, 이렇게 `save()` , `findAll()` 등 기본적인 SQL 메소드 기능을 스프링 데이터 JPA는 알아서 구현해주고 각종 편의기능을 제공한다.

생성 방법은 간단하다.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {
    List<Member> findByUsername(String username);
}
```
- `JpaRepository<엔티티, PK타입>` 만 상속받으면 기본적인 기능은 제공한다
- 기본적인 조회 기능을 제외하고 간단한 조건 조회를 할 때는 메소드명으로 간단하게 쿼리를 만들수도 있는데 그것이 `findByUsername(String username)` 이다
  - 회원의 username을 조건으로 조회하는 것을 만든 것이다
- 순수 JPA Repository 와 비교하면 엄청나게 간단하게 각종 기능을 사용할 수 있는 것이다

<br>

### 테스트
```java
@SpringBootTest
@Transactional
class MemberRepositoryTest {

    @Autowired
    EntityManager em;

    @Autowired
    MemberRepository memberRepository;

    @Test
    public void basicTest() {
        Member member = new Member("member1", 10);
        memberRepository.save(member);

        Member findMember = memberRepository.findById(member.getId()).get();
        assertThat(findMember).isEqualTo(member);

        List<Member> result1 = memberRepository.findAll();
        assertThat(result1).containsExactly(member);

        List<Member> result2 = memberRepository.findByUsername("member1");
        assertThat(result2).containsExactly(member);
    }
}
```
- 순수 JPA Repository를 사용하여 테스트한 코드와 동일하다