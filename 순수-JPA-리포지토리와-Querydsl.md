### 순수 JPA Repository
```java
@Repository
public class MemberJpaRepository {

    private final EntityManager em; // 순수 JPA
    private final JPAQueryFactory queryFactory;

    public MemberJpaRepository(EntityManager em) {
        this.em = em;
        this.queryFactory = new JPAQueryFactory(em); // 이렇게 해도되고 스프링 빈으로 등록해서 주입받아도 됨
    }

    public void save(Member member) {
        em.persist(member);
    }

    public Optional<Member> findById(Long id) {
        Member findMember = em.find(Member.class, id);
        return Optional.ofNullable(findMember);
    }

    public List<Member> findAll() {
        return em.createQuery("select m from Member m", Member.class)
                .getResultList();
    }

    public List<Member> findByUsername(String username) {
        return em.createQuery("select m from Member m where m.username = :username", Member.class)
                .setParameter("username", username)
                .getResultList();
    }
}
```

### 순수 JPA Repository - QueryDSL 추가
```java
@Repository
public class MemberJpaRepository {
    ...
    public List<Member> findAll() {
        return em.createQuery("select m from Member m", Member.class)
                .getResultList();
    }

    public List<Member> findAll_Querydsl() {
        return queryFactory
                .selectFrom(member)
                .fetch();
    }

    public List<Member> findByUsername(String username) {
        return em.createQuery("select m from Member m where m.username = :username", Member.class)
                .setParameter("username", username)
                .getResultList();
    }

    public List<Member> findByUsername_Querydsl(String username) {
        return queryFactory
                .selectFrom(member)
                .where(member.username.eq(username))
                .fetch();
    }
}
```
- 비교를 위해서 순수 JPA 메소드와 바로 밑에 QueryDSL 메소드를 작성함
- 자바 코드로 SQL을 작성하기에 직관적이고 컴파일 때 각종 에러를 잡을 수 있음
- 문자열로 직접 적어야하는 순수 JPA와는 안전성이 차이나는 것을 볼 수 있음

<br>

### JPAQueryFactory 스프링 빈 등록
```java
@Bean
JPAQueryFactory jpaQueryFactory(EntityManager em) {
    return new JPAQueryFactory(em);
}
```
- 위 방식처럼 스프링 빈을 등록하여 생성자 주입을 받을 수 있음
- 또는 순수 JPA Repository에서 작성한것처럼 `EntityManager` 만 생성자 주입받고 그걸로 바로 만들어서 사용해도 됨
- 스프링 빈으로 등록하면 `@RequiredArgsConstructor` 를 사용해서 편하게 생성자 주입받고 코드를 작성할 수 있음
- 반대로 직접 생성해서 사용하면 테스트 시 좀 더 편한 점이 있으므로 편한대로 사용하면 됨

> `EntityManager` 또는 `JPAQueryFactory`가 싱글톤으로 만들어졌기에 동시성 문제가 걱정되겠지만 안해도 됨. 트랜잭션 단위로 실제 엔티티 매니저(영속성 컨텍스트)를 할당해주기 때문.