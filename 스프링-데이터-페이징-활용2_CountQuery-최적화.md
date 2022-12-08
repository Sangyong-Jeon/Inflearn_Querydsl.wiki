### 🚀 CountQuery 최적화
- `PageableExcutionUtils`의 `getPage()`를 사용함
- `getPage(컨텐츠 내용, 해당 쿼리에 사용한 Pageable, count 쿼리를 실행하는 JPAQuery)`

- count 쿼리가 생략 가능한 경우 생략해서 처리함
  - 페이지 시작이면서 컨텐츠 사이즈가 페이지 사이즈보다 작을 때
  - 마지막 페이지일 때 (offset + 컨텐츠 사이즈를 더해서 전체 사이즈 구함)
- count 쿼리 하나라도 줄이는게 좋을 때는 이 방법을 사용함

```java
JPAQuery<Member> countQuery = queryFactory
            .selectFrom(member)
            .leftJoin(member.team, team)
            .where(
                    usernameEq(condition.getUsername()),
                    teamNameEq(condition.getTeamName()),
                    ageGoe(condition.getAgeGoe()),
                    ageLoe(condition.getAgeLoe()));

return PageableExecutionUtils.getPage(content, pageable, () -> countQuery.fetchCount());
```

<br>

### 🚀 `PageableExecutionUtils.getPage()` 살펴보기
<img width="837" alt="image" src="https://user-images.githubusercontent.com/80039556/205843185-e0936d8d-8a82-4f1e-a251-879cf2d5ecf2.png">

원문번역 : 최적화를 적용하는 `Pageable` 및 `LongSupplier`의 정해진 내용을 기반으로 `Page`를 구성합니다. 결과 사이즈 및 `Pageable`을 기반으로 합계를 알아낼 수 있는 경우 `Page` 구성에서 count query를 생략합니다.

- `Pageable.isUnpaged()` : 현재 `Pageable`에 페이징 정보가 포함되어 있지 않은지 여부를 반환함
- `Pageable.isPaged()` : 현재 `Pageable`에 페이징 정보가 포함되어 있는지 여부를 반환함

다음은 해당 코드의 if문을 살펴보겠습니다.
- (pageable에 페이징 정보가 포함되어 있지 않은가?) or (첫 페이지인가?)
  - (pageable에 페이징 정보가 포함되어 있지 않은가?) or (마지막 페이지인가?)
    - `return` count 쿼리를 생략하고 `content.size()`를 넣어서 반환
  - `return` count 쿼리 실행하여 반환
- (content에 값이 있는지) and (마지막 페이지인가?)
  - `return` count 쿼리를 생략하고 `pageable.getOffset()` + `content.size()`를 넣어서 반환
- `return` count 쿼리 실행하여 반환

<br>

### 참고
- `fetchResults()`와 `fetchCount()`는 Deprecated 됐으므로 다음과 같이 수정하면 됨
```java
JPAQuery<Member> countQuery = queryFactory
            .select(member.count())
            .from(member)
            .leftJoin(member.team, team)
            .where(
                    usernameEq(condition.getUsername()),
                    teamNameEq(condition.getTeamName()),
                    ageGoe(condition.getAgeGoe()),
                    ageLoe(condition.getAgeLoe()));

return PageableExecutionUtils.getPage(content, pageable, () -> countQuery.fetchOne());
```