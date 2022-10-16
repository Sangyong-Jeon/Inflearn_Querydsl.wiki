우선 테스트를 실행하기 전 환경설정을 다음과 같이 한다.

```java
@SpringBootTest
@Transactional
public class QuerydslBasicTest {

    @Autowired
    EntityManager em;

    JPAQueryFactory queryFactory; // 동시성 문제는 설계단계에서 해결됐으므로 필드로 빼서 사용해도 됨

    @BeforeEach // 테스트 전에 실행하는 것
    public void before() {
        queryFactory = new JPAQueryFactory(em);
        Team teamA = new Team("teamA");
        Team teamB = new Team("teamB");
        em.persist(teamA);
        em.persist(teamB);

        Member member1 = new Member("member1", 10, teamA);
        Member member2 = new Member("member2", 20, teamA);

        Member member3 = new Member("member3", 30, teamB);
        Member member4 = new Member("member4", 40, teamB);
        em.persist(member1);
        em.persist(member2);
        em.persist(member3);
        em.persist(member4);
    }
}
```

이제 "member1"이라는 회원을 찾는 쿼리를 작성하는 것을 비교해본다.<br>
먼저 JPQL이다.

```java
@Test
public void startJPQL() {
    String qlString = "select m from Member m " +
            "where m.username = :username";

    Member findMember = em.createQuery(qlString, Member.class)
            .setParameter("username", "member1") // 파라미터 바인딩
            .getSingleResult();

    assertThat(findMember.getUsername()).isEqualTo("member1");
}
```

다음은 QueryDsl이다.
```java
@Test
public void startQuerydsl() {
    QMember m = new QMember("m"); // 매개변수에 별칭을 넣는건데 이거 안쓸거라 중요하지 않음. 추후 스태틱 객체를 쓸 것임.

    Member findMember = queryFactory
                .select(m)
                .from(m)
                .where(m.username.eq("member1"))
                .fetchOne();

    assertThat(findMember.getUsername()).isEqualTo("member1");
}
```

두 개의 차이점은 무엇일까?
- JPQL
  - 문법 오류를 실행 시점에서 알 수 있음
  
    <img width="700" alt="image" src="https://user-images.githubusercontent.com/80039556/196013962-bc4abf76-bedc-4ced-ae57-e8929bfb5fe5.png">

    - 물론 컴퓨터가 좋고, IDE마저 좋다면 저렇게 체크해주기도 하지만 빠르게 작성하다보면 못보는 경우도 있다.
  - 파라미터 바인딩을 직접 해줘야함
- QueryDsl
  - 문법 오류를 컴파일 시점에서 찾고, 자바코드로 작성되기에 자동완성 기능으로 문법 오류 발생은 적음
    
    <img width="700" alt="image" src="https://user-images.githubusercontent.com/80039556/196014013-04621b25-c39f-4068-af6e-5a030f1f4d38.png">
  
    - 실행되기 전 컴파일 단계에서 에러를 잡아주기에 빠른 개발 가능
  - 파라미터 바인딩 자동 처리

<br>

- JPAQueryFactory를 필드로 제공하여 사용하는데 이 때 발생할 수 있는 동시성 문제는 어떻게 될까?
  - 스프링 프레임워크는 여러 쓰레드에서 동시에 같은 EntityManager에 접근해도 트랜잭션마다 별도의 영속성 컨텍스트를 제공하기 때문에 동시성 문제는 걱정하지 않아도 된다.

<br>

- 파라미터 바인딩을 자동 처리해준다는게 무슨 장점이 있을까?
  - sql 문자를 직접 더해서 만드는 방식을 쓴다면 SQL Injection 공격을 받을 수 있음
  - QueryDsl은 prepareStatement 파라미터 바인딩처럼 자동사용하므로 SQL인젝션 공격을 방어함
  - prepareStatement는 형식이 미리 지정된 쿼리이다. 따라서 사용자가 sql 공격쿼리를 입력하더라도 문법적인 의미를 가질 수 없음