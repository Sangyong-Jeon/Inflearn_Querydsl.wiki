편리한 데이터 확인을 위해 샘플 데이터를 추가한다.

프로파일과 관련된 내용은 [여기](https://github.com/Sangyong-Jeon/Inflearn_Querydsl/wiki/Profile-어노테이션을-이용해서-각기-다른-환경설정하기)에서 확인한다.

### 🚀 프로파일 설정
- `src/main/resources/application.yml'
```java
spring:
  profiles:
    active: local
```
- 테스트는 기본 `application.yml`을 복사해서 아래 경로로 복사하고, 프로파일을 test로 수정

```java
spring:
  profiles:
    active: test
```
- 이렇게 main소스코드와 테스트 소스 코드 실행시 프로파일 분리

<br>

### 🚀 샘플 데이터 추가
```java
@Profile("local")
@Component
@RequiredArgsConstructor
public class InitMember {

    private final InitMemberService initMemberService;

    @PostConstruct
    public void init() {
        initMemberService.init();
    }

    @Component
    static class InitMemberService {

        @PersistenceContext
        private EntityManager em;

        @Transactional
        public void init() {
            Team teamA = new Team("teamA");
            Team teamB = new Team("teamB");
            em.persist(teamA);
            em.persist(teamB);

            for (int i = 0; i < 100; i++) {
                Team selectedTeam = (i % 2 == 0) ? teamA : teamB;
                em.persist(new Member("member" + i, i, selectedTeam));
            }
        }
    }
}
```

<br>

### 🚀 조회 컨트롤러 추가
```java
@RestController
@RequiredArgsConstructor
public class MemberController {

    private final MemberJpaRepository memberJpaRepository;

    @GetMapping("/v1/members")
    public List<MemberTeamDto> searchMemberV1(MemberSearchCondition condition) {
        return memberJpaRepository.search(condition);
    }
}
```
- 어플리케이션을 실행하여 `http://localhost:8080/v1/members`를 조회하면 모든 회원이 조회됨
- 위 주소에서 `?teamName=teamB` 로 팀이름이 "teamB"인 회원만 조회한다던지
- `?teamName=teamB&ageGoe=31` 로 팀이름이 "teamB"이고 나이가 31이상인지 등 쿼리스트링으로 조건을 붙여 검색 가능