### 1.1.2 IoC 컨테이너의 종류와 사용 방법
* StaticApplicationContext
* GenericApplicationContext
* GenericXmlApplicationContext
* WebApplicationContext

### 1.1.4 웹 애플리케이션의 IoC 컨테이너 구성
웹 애플리케이션 안에서 동작하는 IoC 컨테이너는 두 가지 방법으로 만들어진다. 하나는 스프링 애플리케이션의 요청을 처리하는 서블릿 안에서 만들어지고 것이고, 다른 하나는 웹 애플리케이션 레벨에서 만들어지는 것이다.


**웹 애플리케이션의 컨텍스트 계층구조**

웹 애플리케이션 레벨에 등록되는 컨테이너는 보통 루트 웹 애플리케이션 컨텍스트라고 불린다. 이 컨텍스트는 서블릿 레벨에 등록되는 컨테이너들의 부모 컨테이너가 되고, 일반적으로 전체 계층구조 내에서 가장 최상단에 위치한 루트 컨텍스트가 되기 때문이다.

하나의 컨텍스트에 정의된 AOP 설정은 다른 컨텍스트의 빈에는 영향을 미치지 않는다는 점도 주의해야 한다.

***

> 빠짐 채워 넣어야 함.

***

## 1.3 프로토타입과 스코프
기본적으로 스프링의 빈은 싱글톤으로 만들어진다. 하나의 빈 오브젝트에 동시에 여러 스레드가 접근하기 때문에 상태 값을 인스턴스 변수에 저장해 두고 사용할 수 없다. 따라서 싱글톤의 필드에서 의존관계에 있는 빈에 대한 레퍼런스나 읽기전용 값만 저장해두고 오브젝트의 변하는 상태를 저장하는 인스턴스 변수는 두지 않는다. 

싱글톤이 아닌 빈은 크게 두가지로 나눌 수 있다. 프로토타입 빈과 스코프 빈이다. 물론 싱글톤과 프로토타입도 각각의 스코프의 한 종류다.

### 1.3.1 프로토타입 스코프

**프로토타입 빈의 생명주기와 종속성**

프로토타입 스코프를 갖는 빈은 요청이 있을 때마다 컨테이너가 생성하고 초기화하고 DI까지 해주기도 하지만 일반 빈을 제공하고 나면 컨테이너는 더 이상 빈 오브젝트를 관리하지 않는다. 따라서 프로토타입 빈 오브젝트는 한번 DL이나 DI를 통해 컨테이너 밖으로 전달된 후에는 이 오브젝트는 더 이상 스프링이 관리하는 빈이 아니다. 프로토타입 빈은 컨테이너가 초기 생성 시에만 관여하고 DI 한 후에는 어 디상 신경 쓰지 않기 때문에 빈 오브젝트의 관리는 전적으로 DI 받은 오브젝트에 달려 있다. 그래서 프로토타입 빈은 이 빈을 주입받은 오브젝트에 종속적일 수밖에 없다.

**프로토타입 빈의 용도**

프로토타입 빈은 코드에서 new로 오브젝트를 생성하는 것을 대신하기 위해 사용된다. 매번 새롭게 만들어지는 오브젝트가 컨터에너 내의 빈을 사용해야 하는 경우가 있다. 매번 새로운 오브젝트가 필요하면서 DI를 통해 다른 빈을 사용할 수 있어야 하다면 프로토타입 빈이 가장 적절한 선택이다.

**DI와 DL**
DI를 이용한 코드를 테스트해보면 일단 정상적으로 동작하는 것처럼 보이지만 운영 시스템에 적용하면 매우 심각한 문제가 발견된다.(DI 받은 오브젝트에 종속)

**프로토타입 빈의 DL 전략**
* ApplicationContext, BeanFactory
* ObjectFactory, ObjectFactoryCreatingFactoryBean
* ServiceLocatorFactoryBean
* Provider<T>

### 1.3.2 스코프

**스코프의 종류**

스프링은 싱글톤, 프로토타입 외에 요청(request), 세션(session), 글로벌세션(globalSession), 애플리케이션(application) 네 가지 스코프를 기본적으로 제공한다.

**스코프빈의 사용 방법**

스코프 빈(요청, 세션, 글로벌세션)은 프로토타입 빈과 마찬가지고 Provier나 ObjectFactory 같은 DL 방식으로 사용해야 한다. 스프링이 제공하는 특별한 DI 방법을 이용하면 DI처럼 사용할 수 있다.(프록시의 도움)

* @Scope("session") 과 @Autowired Provier<T>
* @Scope(value="session", proxyMode=ScopedProxyMode.TARGET_CLASS) 과 @Autowired T

## 1.4 기타 빈 설정 메타정보

### 1.4.1 빈 이름

**XML 설정에서의 빈 식별자와 별칭**

* id
* name

**애노테이션에서의 빈 이름**

* @Component public class UserService
* @Bean public UserDao userDao()
* @Component("myuserService") public class UserService
* @Component @Named("myUserService") public class UserService
* @Bean(name="myUserDao") public UserDao userDao()
* @Bean(name={"myUserDao", "userDao"}) public UserDao userDao()

### 1.4.2 빈 생명주기 메소드

**초기화 메소드**

* InitializingBean
* init-method
* @PostConstruct
* @Bean(init-method)

**제거 메소드**

* DisposableBean
* destroy-method
* @PreDestroy
* @Bean(destroyMethod)

### 1.4.3 팩토리 빈과 팩토리 메소드

* FactoryBean 인터페이스
* 스태틱 팩토리 메소드
* 인스턴스 팩토리 메소드
* @Bean 메소드


