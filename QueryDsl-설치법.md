# QueryDsl 설치법

### 사용 환경
- Spring Boot 2.7.4
- Java 8
- Gradle 7.5
- IntelliJ IDEA 2022.02.02 (Ultimate Edition)
- macOS 12.6

<br>

> 참고로 Q 클래스파일은 라이브러리 버전이 바뀔때마다 달라질 수 있으므로 매번 커밋해야한다.<br>
기본적으로 build 폴더를 ignore하기 때문에 여기서는 build 폴더 안에 생성하고 있다.<br>
혹시 build 폴더안에 생성되는 것이 싫다면 경로를 따로 설정하고 그 폴더를 ignore하는 것을 추천한다.

<br>

1. `build.gradle` 에 다음과 같이 querydsl를 추가하기 위한 설정 코드를 넣는다.

```gradle
// querydsl version 정보 추가
buildscript {
    ext {
        queryDslVersion = "5.0.0"
    }
}

plugins {
    id 'org.springframework.boot' version '2.7.4'
    id 'io.spring.dependency-management' version '1.0.14.RELEASE'
    //querydsl plugins 추가
    id "com.ewerk.gradle.plugins.querydsl" version "1.0.10"
    id 'java'
}

group = 'study'
version = '0.0.1-SNAPSHOT'
sourceCompatibility = '1.8'

configurations {
    compileOnly {
        extendsFrom annotationProcessor
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    //querydsl dependencies 추가
    implementation "com.querydsl:querydsl-jpa:${queryDslVersion}"
    annotationProcessor "com.querydsl:querydsl-apt:${queryDslVersion}"

    compileOnly 'org.projectlombok:lombok'
    runtimeOnly 'com.h2database:h2'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

tasks.named('test') {
    useJUnitPlatform()
}

//== querydsl 설정 추가 ==//

// querydsl에서 사용할 경로
def querydslDir = "$buildDir/generated/querydsl"

// JPA 사용 여부와 사용할 경로 지정
querydsl {
    jpa = true
    querydslSourcesDir = querydslDir
}

// build 시 사용할 sourceSet 추가
sourceSets {
    main.java.srcDir querydslDir
}

// querydsl이 compileClassPath를 상속하도록 설정
configurations {
    querydsl.extendsFrom compileClasspath
}

// querydsl 컴파일시 사용할 옵션 설정
compileQuerydsl {
    options.annotationProcessorPath = configurations.querydsl
}

//== querydsl 설정 끝 ==//
```

2. 우측에 Gradle을 클릭해서 리로드하거나 `build.gradle` 파일 우측 상단에 비슷하게 생긴 작은 버튼을 눌려 라이브러리를 설치한다.
<img width="465" alt="image" src="https://user-images.githubusercontent.com/80039556/193440316-7c2b80f4-4c95-430d-9234-8ab23eccd58c.png">

3. 다시 우측의 Gradle을 선택한 후 Tasks -> other 폴더안에 `compileQuerydsl` 을 클릭하여 컴파일을 실행한다.
<img width="700" alt="image" src="https://user-images.githubusercontent.com/80039556/193440341-fedbbdea-3802-4fa8-be89-fe2c83aa480c.png">

4. 내 프로젝트 폴더 안에 build -> generated 폴더안에 Q 클래스가 생성됐는지 확인한다.
<img width="342" alt="image" src="https://user-images.githubusercontent.com/80039556/193440374-c6a821cc-dafc-4f13-8ac7-256789455710.png">

> 이 때 주의할 점은 src 폴더안의 generated 폴더가 아니라, build 폴더안에 generated 폴더안이라는 것을 명심하자.

5. 만약 build 폴더가 안보인다면 프로젝트를 보여주는 공간의 설정을 눌려서 제외된 파일 표시를 클릭하자.
<img width="651" alt="image" src="https://user-images.githubusercontent.com/80039556/193440419-7c8f3b40-f4f0-4772-a21b-d9728a12b4de.png">

<br>
<br>

# build 폴더 삭제하기 (컴파일한 Q클래스 삭제)
1. 해당 프로젝트 경로에 들어가서 gradlew 실행파일로 clean 명령어를 실행시켜 삭제하기
<img width="500" alt="image" src="https://user-images.githubusercontent.com/80039556/193440903-f95602b1-c089-4a57-9b12-fb5ad84fb6ad.png">

> 반대로 `./gradlew compileQuerydsl` 명령어를 입력해서 컴파일 가능

2. 인텔리제이 우측의 Gradle -> Tasks -> build -> clean 실행시켜 삭제하기
<img width="250" alt="image" src="https://user-images.githubusercontent.com/80039556/193440960-9028f2ab-721a-424d-97b3-81c74c625a82.png">
