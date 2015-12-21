# 6장 
### 6.3.1 다이내믹 프록시와 팩토리 빈
* UserService
* UserServiceImpl
* UserServiceTx

### 6.3.2 다이내믹 프록시
* UserService
* UserServiceImpl
* UserServiceTx

### 6.3.3 다이내믹 프록시를 이용한 트랜잭션 부가기능
* UserService
* UserServiceImpl
* TransactionHandler implements InvocationHandler

6.3.4 다이내믹 프록시를 위한 팩토리 빈
* UserService
* UserServiceImpl
* userService : TxProxyFactoryBean
* TxProxyFactoryBean implements FactoryBean<Object>

6.4.3 ProxyFactoryBean
* UserService
* UserServiceImpl
* userService : ProxyFactoryBean
* TransactionAdvice implements MethodInterceptor
* transactionPointcht : NameMatchMethodPointcut
* transactionAdvisor : DefaultPointcutAdvisor
