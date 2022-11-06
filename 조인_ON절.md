ON절을 활용한 조인 (JPA 2.1부터 지원)
1. 조인 대상 필터링
2. 연관관계 없는 엔티티 외부조인

### 1. 조인 대상 필터링
- 회원과 팀을 조인하면서, 팀 이름이 teamA인 팀만 조인, 회원은 모두 조회
```java
/**
* 예) 회원과 팀을 조인하면서, 팀 이름이 teamA인 팀만 조인, 회원은 모두 조회
* JPQL: SELECT m, t FROM Member m LEFT JOIN m.team t ON t.name = 'teamA'
* SQL: SELECT m.*, t.* FROM Member m LEFT JOIN Team t ON m.TEAM_ID = t.id AND t.name = 'teamA'
*/
@Test
public void join_on_filtering() {
    List<Tuple> result = queryFactory
        .select(member, team)
        .from(member)
        .leftJoin(member.team, team).on(team.name.eq("teamA"))
        .fetch();

    for (Tuple tuple : result) {
        System.out.println("tuple = " + tuple);
    }
}
/* 출력 결과
t=[Member(id=3, username=member1, age=10), Team(id=1, name=teamA)]
t=[Member(id=4, username=member2, age=20), Team(id=1, name=teamA)]
t=[Member(id=5, username=member3, age=30), null]
t=[Member(id=6, username=member4, age=40), null]
*/
```

> on절을 활용해 조인 대상을 필터링 할 때, 외부조인이 아니라 내부조인(inner join)을 사용하면, where절에서 필터링하는 것과 기능이 동일하다.<br>
따라서 on절을 활용한 조인 대상 피렅링을 사용할 때, 내부조인이면 익숙한 where절로 해결하고, 정말 외부조인이 필요한 경우에만 이 기능을 사용하자

<br>

### 2. 연관관계 없는 엔티티 외부 조인
- 회원의 이름이 팀 이름과 같은 대상 외부 조인
```java
/**
* 연관관계 없는 엔티티 외부조인
* 예) 회원의 이름이 팀 이름과 같은 대상 외부 조인
* JPQL : SELECT m, t FROM Member m LEFT JOIN Team t ON m.username = t.name
* SQL : SELECT m.*, t.* FROM Member m LEFT JOIN Team t ON m.username = t.name
*/
@Test
public void join_on_no_relation() {
    em.persist(new Member("teamA"));
    em.persist(new Member("teamB"));
    em.persist(new Member("teamC"));

    List<Tuple> result = queryFactory
        .select(member, team)
        .from(member)
        .leftJoin(team).on(member.username.eq(team.name))
        .fetch();

    for (Tuple tuple : result) {
        System.out.println("tuple = " + tuple);
    }
}
/* 출력결과
t=[Member(id=3, username=member1, age=10), null]
t=[Member(id=4, username=member2, age=20), null]
t=[Member(id=5, username=member3, age=30), null]
t=[Member(id=6, username=member4, age=40), null]
t=[Member(id=7, username=teamA, age=0), Team(id=1, name=teamA)]
t=[Member(id=8, username=teamB, age=0), Team(id=2, name=teamB)]
*/
```

- 하이버네이트 5.1부터 `on`을 사용해서 서로 관계가 없는 필드를 외부 조인하는 기능이 추가됨. 물론 내부조인도 가능
- 이 때 문법을 잘 봐야함. `leftJoin()` 부분에 일반 조인과 다르게 엔티티 하나만 들어감
  - 일반 조인 : `leftJoin(member.team, team)`
  - on 조인 : `from(member).leftJoin(team).on(xxx)`