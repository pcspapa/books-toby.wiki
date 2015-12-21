# 6장 
### 6.3.1 다이내믹 프록시와 팩토리 빈
* UserService
* UserServiceImpl
* UserServiceTx

### 6.3.3 다이내믹 프록시를 이용한 트랜잭션 부가기능
* UserService
* UserServiceImpl
* TransactionHandler implements InvocationHandler

### 6.3.4 다이내믹 프록시를 위한 팩토리 빈
* UserService
* UserServiceImpl
* userService : TxProxyFactoryBean
* TxProxyFactoryBean implements FactoryBean<Object>

### 6.4.3 ProxyFactoryBean
* UserService
* UserServiceImpl
* userService : ProxyFactoryBean
* TransactionAdvice implements MethodInterceptor
* transactionPointcht : NameMatchMethodPointcut
* transactionAdvisor : DefaultPointcutAdvisor

### 6.5.4 AOP란 무엇인가?
* 트랜잭션 서비스 추상화
* 프록시와 데코레이터 패턴
* 다이내믹 프록시와 프록시 팩토리 빈
* 자동 프록시 생성 방법과 포인트컷
* 부가기능의 모듈화
* AOP:에스펙트 지향 프로그래밍

### 6.5.7 AOP 네임스페이스
* <aop:config> : AspectJAdvisorAutoProxyCreator
* <aop:pointcut> : AspectJExpressionPointcut
* <aop:advisor> : DefaultBeanFactoryPointcutAdvisor

### 6.6.1 트랜잭션 정의
트랜잭션 전파(transaction propagation)
격리수준(isolation level)