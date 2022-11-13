### 🚀 CASE 문
- select, 조건절(where), order by에서 사용가능

<br>

### 🚀 `case` 문을 정말 써야할까?
- 가급적이면 DB에서 해결 X
  - 지금 같은 예제에서는 X, 꼭 필요한 경우에만 O
- DB에서 데이터를 바꾸고, 변환하고, 보여주는건 X
  - 변환 작업은 애플리케이션이나 프레젠테이션 레이어에서 할 것
- DB는 최소한의 필터링과 그룹핑으로 데이터를 줄이는 일만 하기

<br>

## 예시

### 단순한 조건
- 회원 나이가 10이면 "열살", 
- 20이면 "스무살", 
- 그 외는 "기타"
```java
@Test
public void basicCase() {
    List<String> result = queryFactory
        .select(member.age
            .when(10).then("열살")
            .when(20).then("스무살")
            .otherwise("기타"))
        .from(member)
        .fetch();
}
```

<br>

### 복잡한 조건
- 회원 나이가 0 ~ 20이면 "0~20살", 
- 21 ~ 30이면 "21~30살", 
- 그 외는 "기타"
```java
@Test
public void complexCase() {
    List<String> result = queryFactory
        .select(new CaseBuilder()
            .when(member.age.between(0, 20)).then("0~20살")
            .when(member.age.between(21, 30)).then("21~30살")
            .otherwise("기타"))
        .from(member)
        .fetch();
}
```

### orderBy에서 Case 문 함께 사용
- 0 ~ 30살이 아닌 회원을 가장 먼저 출력
- 0 ~ 20살 회원 출력
- 21 ~ 30살 회원 출력
```java
@Test
public void orderByComplexCase() {
    NumberExpression<Integer> rankPath = new CaseBuilder()
        .when(member.age.between(0, 20)).then(2)
        .when(member.age.between(21, 30)).then(1)
        .otherwise(3);

    List<Tuple> result = queryFactory
        .select(member.username, member.age, rankPath)
        .from(member)
        .orderBy(rankPath.desc())
        .fetch();

    for (Tuple tuple : result) {
        String username = tuple.get(member.username);
        Integer age = tuple.get(member.age);
        Integer rank = tuple.get(rankPath);
        System.out.println("username = " + username + " age = " + age + " rank = " + rank);
    }
}
/*
username = member4 age = 40 rank = 3
username = member1 age = 10 rank = 2
username = member2 age = 20 rank = 2
username = member3 age = 30 rank = 1
*/
```

- JPQL
```sql
select
    member1.username,
    member1.age,
    case
        when (member1.age between 0 and 20) then 2
        when (member1.age between 21 and 30) then 1
        else 3
    end
from
    Member member1
order by
    case
        when (member1.age between 0 and 20) then 2
        when (member1.age between 21 and 30) then 1
        else 3
    end desc;
```

> Querydsl은 자바 코드로 작성하기 때문에 `rankPath`처럼 복잡한 조건을 변수로 선언해서 `select`절, `orderBy`절에서 함께 사용 가능