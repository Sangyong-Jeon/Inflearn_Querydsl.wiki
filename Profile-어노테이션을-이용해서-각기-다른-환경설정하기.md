로컬, 테스트, 실제 운영을 하기위한 배포 및 실행을 할 때, 각기 다른 설정을 주거나 각 설정에 맞는 Bean을 가져와서 사용하고 싶을 수 있다.

예를 들면
- 샘플 데이터를 테스트할 때만 추가하고 싶을 때
- 테스트 DB는 MySQL로 하고, 실제 서버는 Oracle로 실행
- ...

이럴 때 `@Profile`을 사용하여 각기 다른 설정을 한다.

<br>

### 🚀 프로파일 설정
- `src/main/resources/application.yml`
```java
spring:
  profiles:
    active: local
```

<br>

- `src/test/resources/application.yml`
  - 테스트를 할 때는 `test` 폴더 안에 있는 `application.yml`이 우선권을 가짐
```java
spring:
  profiles:
    active: test
```

<br>

이렇게 환경설정을 다르게 하면 main 소스코드와 테스트 소스 코드 실행시 프로파일을 분리할 수 있음

또한 파일을 분리하는 것이 아닌, 하나의 파일에서 `---`구분자를 이용해 프로필별로 구분할 수도 있음

```java
spring:
  profiles:
    active: local

---

spring:
  profiles: local

server:
  port: 8080

---

spring:
  profiles: test

server:
  port: 8081

---

spring:
  profiles: real

server:
  port: 8082
```
- local, test, real 이라는 3개의 프로필을 정함
- default 옵션으로는 local 프로필로 동작하게 됨

<br>

### 사용예시
```java
@Configuration
public class Config {
  @Bean
  @Profile("local")
  public Server localServer() {
    return new LocalServer();
  }

  @Bean
  @Profile({"test", "real"})
  public Server testServer() {
    return new TestServer();
  }

  @Bean
  @Profile("!local & !test & !real")
  public Server otherServer() {
    return new OtherServer();
  }
}
```
- 이런 식으로 프로필을 하나 또는 복수개를 설정할 수 있고, 산술연산자도 사용 가능하다