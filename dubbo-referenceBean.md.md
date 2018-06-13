dubbo在xml中配置的`<dubbo:reference/>`或者使用注解`@Reference` 会解析成一个`ReferenceBean`的对象
![referenceBean](http://7xrv3c.com1.z0.glb.clouddn.com/github/images/referenceBean.png)    
`ReferenceBean`实现了`InitializingBean`在`afterPropertiesSet`方法中初始化Dubbo的RPC代理Bean,
1. 配置`ConsumerConfig`,`ApplicationConfig`,`ModuleConfig`,`RegistryConfig`,`MonitorConfig`
2. 实现了`FactoryBean`，再`getObject`中初始化代理对象并缓存起来
3. 初始化RPC代理对象
    1. 检查interface (是否配置`generic`,是否为接口,配置的method是否存在于接口中)
    2. resolve 解析服务点对点直连地址
    3. 根据配置生产配置map
    4. 创建proxy

## 创建proxy
1. 检查是否为injvm引用(本地jvm是否存在服务),存在就从本地获取服务，否则判断是否配置了点对点直连的地址，没有配置就走注册中心获取url并且注册到监控中心(monitor)(当配置了Monitor时)。最终根据参数map以及服务地址生成引用服务的urls(包含了多个服务地址)
2. 使用`Protocol`根据生成的服务引用url来生成一个`Invoker`,有多个服务地址时会使用`ClusterInvoker`(默认是`FailoverCluster`(失败转移)),生成cluster时使用`Directory`内部封装了路由(`router`)的逻辑,(router)在`Directory`中的`list`方法获取多个`invoker`时使用路由重新生成url
3. 使用`ProxyFactory`生成代理对象 默认有`JDK`和`Javassist`两种实现