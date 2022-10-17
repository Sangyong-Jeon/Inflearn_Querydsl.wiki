QueryDsl이 제공하는 Q타입을 생성하는 방법은 2가지입니다.
```java
QMember qMember = new QMember("member1"); // 별칭 직접 지정
QMember qMember = QMember.member; // 기본 인스턴스 사용
```
이렇게 별칭을 직접 사용하여 생성하는 방식과 기존에 만들어져 있는 static 필드를 사용하는 방법입니다.
보통은 static 필드를 사용합니다.

<img width="724" alt="image" src="https://user-images.githubusercontent.com/80039556/196175142-691c6308-2279-4711-b624-7164ddbd5afb.png">

static 필드는 위 사진과 같이 Q타입을 만들면 자동적으로 생성되어있습니다.

<br>

# 사용예시
<img width="615" alt="image" src="https://user-images.githubusercontent.com/80039556/196175071-671fc1f4-ff89-4dfc-9489-07445b48bdba.png">

처음에 테스트했던 이 코드는 별칭을 직접 지정하여 생성하는 방식을 사용하고 있습니다.

이것을 static 필드를 사용하는 코드로 바꿔보겠습니다.

<br>

<img width="606" alt="image" src="https://user-images.githubusercontent.com/80039556/196175504-37af913e-412e-4df0-ae30-e708a1536226.png">

static 필드를 사용했기에 불필요한 인스턴스 생성을 사용하지 않았고 간결해졌습니다.

이제 여기서 더욱 간결하게 사용해보겠습니다.

<br>

<img width="594" alt="image" src="https://user-images.githubusercontent.com/80039556/196175759-6cb7eaf7-f961-4269-a4fc-db0fbc582c0c.png">

아예 `QMember`가 들어가는 자리에 사용하면 되는데 이러면 쓰기 불편하니 다음과 같은 과정을 거칩니다.

<br>

<img width="718" alt="image" src="https://user-images.githubusercontent.com/80039556/196175879-01ecc087-3544-4649-9339-045dd9b0351f.png">

static 필드를 더욱 쉽게 사용하기 위해서 JDK1.5부터 지원하는 static import를 사용합니다.

정적 필드를 import static을 사용해서 클래스명 없이 바로 사용할 수 있습니다.

<br>

<img width="387" alt="image" src="https://user-images.githubusercontent.com/80039556/196176849-4af2e414-aabf-400f-a81e-00f8d69abce4.png">
<br>
<img width="612" alt="image" src="https://user-images.githubusercontent.com/80039556/196175962-fbe63dce-06bc-497b-82b2-fae786f15440.png">

이렇게 static 필드를 사용해서 더욱 간결하게 사용할 수 있습니다.

<br>

### 🤔 대부분의 경우 이렇게 사용하지만 별칭을 사용하는 상황은 어떤 상황일까요?

셀프조인을 한 상태, 즉 같은 테이블을 조인해야하는 상황이 온다면 별칭을 사용해서 직접 생성해주어야합니다.

그 외의 경우에는 static 필드인 기본 인스턴스를 사용하는것이 좋습니다.

> 참고로 QueryDsl을 사용했을 때 어떤 JPQL이 만들어졌는지 알고싶다면 `application.yml` 또는 `application.properties`에 `spring.jpa.properties.hibernate.use_sql_comments: true` 를 넣어주면 됩니다.