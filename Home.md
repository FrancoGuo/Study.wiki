1.安装新的软件和执行命令需要admin权限问题
公司内部网盘地址（包括idea,java软件安装包）
[\\corp.gwpnet.com\dfs\SP\IT\pcsolar\software](file://corp.gwpnet.com/dfs/SP/IT/pcsolar/software)

2.配置windows高级环境变量问题.


CollectionUtils.isEmpty

long time = System.currentTimeMillis();

e.getLocalizedMessage()
@Service
//@RocketMQMessageListener(topic = "${policy_landing_push_ri}", consumerGroup = "${GID_push_ri_tcp}")
//public class PolicyLandingRiConsumer implements RocketMQListener<MessageExt> {
//    @Autowired
//    private SubmitPolicyToRiController submitPolicyToRiController;
//
//    @Override
//    public void onMessage(MessageExt message) {
//        System.out.printf("------- PolicyLandingRiConsumer received message, msgId: %s, body:%s \n", message.getMsgId(), new String(message.getBody()));
//        String json = new String(message.getBody());
//        if (json.equals("{}"))
//            return;
//        BusiReq<MidPolicyApplicationVO> busi = JsonTool.toObjectWithTclass(json, BusiReq.class, MidPolicyApplicationVO.class);
//
//        submitPolicyToRiController.saveRiskUnitTransformation3New(busi);
//    }
//}




//    @Resource
//    RocketMQTemplate rocketMQTemplate;
//    @Value("${core_to_eb_policy_landing}")
//    String topicCallback;



RocketMQListener
restTemplate.postForEntity
privatestaticGsonBuildergsonBuilder=newGsonBuilder()
.setPrettyPrinting()
.serializeNulls()
.setDateFormat("yyyy-MM-ddHH:mm:ss");


RedisTemplate：
1）、可以存储任意类型，含对象。
2）、序列化采用jdk的，如：

From <https://blog.csdn.net/weixin_30474613/article/details/96068465> 

gson.fromJson






[Java 8 Optional 类 | 菜鸟教程 (runoob.com)](https://www.runoob.com/java/java8-optional-class.html)



import com.google.gson.JsonElement; //导入方法依赖的package包/类 public Module(JsonObject definition, boolean submodule) throws Exception { name = String.format("%s Module", definition.get("name").getAsString()); this.submodule = submodule; remarks = new ArrayList<String>(); if (definition.has("remarks")) { JsonElement jsonRemarks = definition.get("remarks"); for (JsonElement value : jsonRemarks.getAsJsonArray()) { remarks.add(value.getAsString()); } } JsonObject jsonStates = definition.get("states").getAsJsonObject(); states = new ConcurrentHashMap<String, State>(); for (Entry<String, JsonElement> entry : jsonStates.entrySet()) { State state = State.build(this, entry.getKey(), entry.getValue().getAsJsonObject()); states.put(entry.getKey(), state); } }

From <https://vimsky.com/examples/detail/java-method-com.google.gson.JsonElement.getAsJsonArray.html> 

JsonElementelement=JsonParser.parseString(value);
JsonArrayasJsonArray=element.getAsJsonArray();





importorg.springframework.data.jpa.repository.JpaSpecificationExecutor;
importorg.springframework.data.jpa.repository.Query;
importorg.springframework.data.repository.CrudRepository;
importorg.springframework.transaction.annotation.Transactional;

@PostConstruct
spring-boot-starter-cache
JpaRepository
PagingAndSortingRepository
QueryByExampleExecutor
[微服务安全 - 随笔分类 - caofanqi - 博客园 (cnblogs.com)](https://www.cnblogs.com/caofanqi/category/1636480.html)
openFeign

nacos
@Entity


BeanUtils.copyProperties(channelAccess,entity);


importcom.fasterxml.jackson.annotation.JsonFormat;
importcom.fasterxml.jackson.annotation.JsonIgnoreProperties;
importjavax.persistence.Column;
importjavax.persistence.Entity;
importjavax.persistence.Id;
importjavax.persistence.Table;

@Enumerated(EnumType.STRING)
@JsonFormat(locale="zh",timezone=TimezoneConstant.ASIA_SHANGHAI,pattern="yyyy-MM-ddHH:mm:ss")
@Lob

newGson().toJson





渠道接口，
（如果请求的参数有变化需要修改接口，否则不用）
商品配置。

EB部分应用部署手册全链路冒烟测试手册
EB oms-service- v2 JUNIT 测试
发布流程，release 流程。
target setting

做两次生产发版熟悉release流程，然后重点去看商品配置的代码，不管最终年龄这个属性要不要真的改，都假设要改的话该怎么改，这样对商品代码和数据表才吃的透


StringUtils.isAnyBlank


  RLock rLock = redissonClient.getLock(APPROVAL_KEY + orderCode);




[Java程序员的日常—— IOUtils总结 - xingoo - 博客园 (cnblogs.com)](https://www.cnblogs.com/xing901022/p/5978989.html)


Datestart=Date.from(LocalDateTime.now().atZone(ZoneId.systemDefault()).toInstant());



importjava.lang.annotation.*;

@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)





importorg.mapstruct.Mapper;
importorg.mapstruct.Mapping;
importorg.mapstruct.Mappings;
importorg.mapstruct.factory.Mappers;

BigDecimal



关于属性的映射，apache的BeanUtil. copyProperties

From <https://blog.csdn.net/weixin_42272869/article/details/122344769> 





@Mapper(componentModel="spring")
publicinterfaceCvrgMappingConverter{
@Bean


@Configuration
@ConfigurationProperties(prefix="shuidi")




publicIPolicyQueryServiceexecute(StringqueryType){

Map<String,IPolicyQueryService>beansOfType=applicationContext.getBeansOfType(IPolicyQueryService.class);
for(Map.Entry<String,IPolicyQueryService>serviceEntry:beansOfType.entrySet()){
IPolicyQueryServicevalue=serviceEntry.getValue();
if(value.getQueryType(queryType)){
returnvalue;
}
}
returnnull;
}

ProCAgent

From <https://dev.azure.com/swissre/CHINAPLAT-IPTIQCHINA/_workitems/edit/984407> 



https://dev.azure.com/swissre/CHINAPLAT-IPTIQCHINA/_workitems/edit/984407
@Qualifier

privateValidatorvalidator;
DateTimeUtil.format(premiumCalVO.getInsEndDate(),"yyyy-MM-ddHH:mm:ss");


StringlinkId=IdUtils.id32();
setChannel
ChannelVO
getChannel
pendingData

diffData


//修改和状态审核
vo.setChannelCode(channel.getChannel().getComid());
vo.setChannelName(channel.getChannel().getName());
vo.setPendingData(gson.toJson(channel));
vo.setRemark(channel.getRemark());
log.info("渠道修改审核调用审核接口-{}",gson.toJson(vo));
ResultreviewResult=channelReviewService.save(vo);
log.info("渠道修改审核接口返回-{}",reviewResult.getMsg());
returnreviewResult;




[规则引擎简介zz - 风生水起 - 博客园 (cnblogs.com)](https://www.cnblogs.com/end/p/15399338.html)

	1. 开发的一些流程已经需要再哪个网站申请，查看信息
	2. vpn太慢了
	3. 规则引擎
	4. 商品中心，产品中心，维护和配置，投保页面联动。 产品的投保规则，核保规则。控制投保人范围，性别，投保任务书。核保规则引擎。spi, 产品同步核保规则。特约，在产品层管理。生产单证。告知页面。责任？方案，条款，计划投保，产品的子集，商品，承保要素，风险要素，产品中心对接。商品中心没有api 输出去。 商品中心对象，生产H5页面。产品组合在产品，产品组合是方案定义，打包到商品中心销售。哪些方案放在商品中心。



RedisCacheManager
[RedisTemplate map集合使用说明-opsForHash(三)_椰汁菠萝的博客-CSDN博客_opsforhash](https://blog.csdn.net/suo082407128/article/details/86231433)

JWT       

smartgatewaypotal
FlywayConfig

公共配置
CommonController

单一职责原则：一个类值负责一个功能的职责

开闭原则：扩展开放，修改关闭。

里氏代换原则：使用父类的地方都能使用子类对象

依赖倒转原则：针对接口编程，

接口隔离原则：针对不同部分用专门接口，不用总接口，需要哪些接口就用哪些接口

迪米特法则： 软件实体类，尽量不与其他实体类发生关系相互作用，对外都统一的暴露接口就行了
————————————————
版权声明：本文为CSDN博主「IT-source」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/villainy13579/article/details/93507954


@FeignClient

[SpringCloud 服务间互相调用 @FeignClient注解 - zsq_fengchen - 博客园 (cnblogs.com)](https://www.cnblogs.com/zhaosq/archive/2019/10/28/11675639.html)

/**
*nacos服务发现
*/
privateNacosNamingServicenacosNamingService;


NacosAddress



importcom.aliyun.openservices.ons.api.Message;
MimeBodyPart

ObjectUtils.isEmpty


[GitHub - liuyueyi/spring-boot-demo: Spring Boot & Spring Cloud & Spring Security Demo Case（Spring学习示例实战项目）](https://github.com/liuyueyi/spring-boot-demo)

[ONS发布订阅消息 - kaleidoscopic - 博客园 (cnblogs.com)](https://www.cnblogs.com/kaleidoscope/p/9767951.html)
import com.aliyun.openservices.ons.api.Action;
import com.aliyun.openservices.ons.api.ConsumeContext;
import com.aliyun.openservices.ons.api.Message;
import com.aliyun.openservices.ons.api.MessageListener;

From <https://www.cnblogs.com/kaleidoscope/p/9767951.html> 

import com.aliyun.openservices.ons.api.PropertyKeyConst;
import com.aliyun.openservices.ons.api.bean.Subscription;
import org.springframework.stereotype.Component;
importorg.apache.http.Header;
importorg.apache.http.HttpEntity;
importorg.apache.http.HttpRequest;
importorg.apache.http.HttpResponse;
importorg.apache.http.HttpStatus;
importorg.apache.http.NameValuePair;
importorg.apache.http.client.CookieStore;
importorg.apache.http.client.config.CookieSpecs;
importorg.apache.http.client.config.RequestConfig;
importorg.apache.http.client.entity.UrlEncodedFormEntity;
importorg.apache.http.client.methods.CloseableHttpResponse;
importorg.apache.http.client.methods.HttpGet;
importorg.apache.http.client.methods.HttpPost;


ArrayUtils.contains
importjava.util.concurrent.TimeUnit;

commons-httpclient
commons-logging


javax.servlet</groupId>

<artifactId>servlet-api



com.google.protobuf
freemarker

org.apache.ant


org.apache.skywalking.apm.toolkit.trace

java.util.concurrent.ThreadPoolExecutor;


	 CompletableFuture.supplyAsync(() -> {
 CompletableFuture.supplyAsync(() -> {

	Thread.sleep(3000L);




[java之optional 和isPresent();的理解与学习](https://www.cnblogs.com/zxh06820/p/13290360.html)
引用-----------
optional
从 Java 8 引入的一个很有趣的特性是 Optional  类。Optional 类主要解决的问题是臭名昭著的空指针异常（NullPointerException） —— 每个 Java 程序员都非常了解的异常。
 
isPresent();
为了判断查询的类对象是否存在，采用此方法
 
Optional<Course> optional = courseDao.findById(courseId);
if(optional.isPresent()){
//.isPresent()一般与.get()方法合用，当optional中存在course时，optional.isPresent()值为true，通过get（）方法返回对象。
optional.get();
...
}

From <https://www.cnblogs.com/zxh06820/p/13290360.html?utm_source=tuicool> 


[SpringData之Spring-Redis使用 - 简书 (jianshu.com)](https://www.jianshu.com/p/5f7f30ab259c)

[redis怎么存储mysql表_Redis 存储SQL表格 方法_瓖嘉的博客-CSDN博客](https://blog.csdn.net/weixin_34777998/article/details/113294558)
[mysql表如何使用redis保存？ - 走看看 (zoukankan.com)](http://t.zoukankan.com/shengulong-p-10995116.html)

importorg.redisson.api.RLock;
importorg.redisson.api.RedissonClient;

StringreqStr=JSON.toJSONString(map);
@Scheduled


[Redis存储对象的三种方式_懒虫虫~的博客-CSDN博客_redis存储对象](https://blog.csdn.net/jike11231/article/details/117790600)





[如何使用Swagger工具生成接口文档_云测 CloudTest_常见问题_华为云 (huaweicloud.com)](https://support.huaweicloud.com/testman_faq/testman_faq_0007.html)   
api 接口

[升级spring boot异常：spring循环依赖_SangBigYe的博客-CSDN博客_spring升级版本导致报错](https://blog.csdn.net/CutelittleBo/article/details/122411294)

[手把手教你搭建SpringCloud项目_草莓奶冻°的博客-CSDN博客_springcloud项目搭建](https://blog.csdn.net/Mael_Xu/article/details/123131326)


importorg.apache.http.conn.ssl.DefaultHostnameVerifier;
importorg.apache.http.conn.ssl.SSLConnectionSocketFactory;





importorg.redisson.api.RLock;
importorg.redisson.api.RedissonClient;

NacosNamingService

operations.set(redisKey, accessJson);


importcom.aliyun.openservices.ons.api.Message;
importcom.aliyun.openservices.ons.api.OnExceptionContext;
importcom.aliyun.openservices.ons.api.SendCallback;
importcom.aliyun.openservices.ons.api.SendResult;
importcom.aliyun.openservices.ons.api.bean.ProducerBean;



Optional
isPresent

CompletableFuture
#连接池最大连接数（使用负值表示没有限制）
spring.redis.lettuce.pool.max-active=8
#连接池最大阻塞等待时间（使用负值表示没有限制）
spring.redis.lettuce.pool.max-wait=-1
#连接池中的最大空闲连接
spring.redis.lettuce.pool.max-idle=8
#连接池中的最小空闲连接
spring.redis.lettuce.pool.min-idle=0
#连接超时时间（毫秒）
spring.redis.timeout=30000
#缓存
spring.cache.redis.time-to-live=-1

[spring boot 集成 redis lettuce - taiyonghai - 博客园 (cnblogs.com)](https://www.cnblogs.com/taiyonghai/p/9454764.html)
[SpringBoot的redis连接池lettuce参数配置优化建议 - 百度文库 (baidu.com)](https://wenku.baidu.com/view/7bf9aa38ff4ffe4733687e21af45b307e871f9e8.html)


spring:
  redis:
    lettuce:
      cluster:
        refresh:
          adaptive: true		#拓扑动态感应即客户端能够根据 redis cluster 集群的变化，动态改变客户端的节点情况，完成故障转移。
          period: 60s			#刷新redis集群状态周期时间
    timeout: 60s				#连接redis的最大等待时间
————————————————
版权声明：本文为CSDN博主「好大的月亮」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/weixin_43944305/article/details/124322595

importcom.xxl.job.core.biz.model.ReturnT;
importcom.xxl.job.core.handler.annotation.XxlJob;
newString(message.getBody(),StandardCharsets.UTF_8);




com.aliyun.openservices.ons.api.bean.Subscription






@Async("logTaskExecutor")





byte[]fileByte;
fileByte=file.getBytes();
Stringbase64=Base64.getEncoder().encodeToString(fileByte);


Authenticationauthentication=SecurityContextHolder.getContext().getAuthentication();
Stringname=authentication.getName();
SsoUserVOssoUserVO=JSON.parseObject(name,SsoUserVO.class);
returnssoUserVO.getAadUserVO().getMail();

wrapper.and(wq->wq
.eq(CommissionReview::getAuditorPool,"").or()
.isNull(CommissionReview::getAuditorPool).or()
.eq(CommissionReview::getAuditorPool,UserUtils.getRoleCode()).or()
.eq(CommissionReview::getAuditor,UserUtils.getUser()));
wrapper.orderByDesc(CommissionReview::getSettlementCode);



@Auth

@Service(IUnderwritingService.DEF+IUnderwritingService.SERVICE_NAME)

redissonClient.getLock

service-policy:   generatePolicyNoDefault  方法


承保出单接口上增加核保通过时间校验



I the second half year, I will improve the support work of partner onboarding, and reconstruct the partner module。

From <https://swissre.mytandem.eu/#/check-ins/view/17433/> 

[MyFeedback & Performance (mytandem.eu)](https://swissre.mytandem.eu/#/check-ins/view/17433/)

importcom.alibaba.nacos.api.naming.pojo.Instance;
importcom.alibaba.nacos.client.naming.NacosNamingService;

importcom.aliyun.openservices.ons.api.bean.Subscription;

importcom.aliyun.openservices.ons.api.Action;
importcom.aliyun.openservices.ons.api.Message;
importorg.redisson.api.RedissonClient;

redissonClient.getList
[Redisson的基本使用 - 摇滚驴 - 博客园 (cnblogs.com)](https://www.cnblogs.com/terrance-swn/p/15371700.html)

2. ceilingKey(K key)：它与上一个 key 具有相同的工作，但唯一的不同是它不包含mapped-keys。它仅返回大于或等于给定 key 的最小 key ，否则返回NULL。 。

From <https://vimsky.com/examples/usage/treemap-ceilingentry-and-ceilingkey-methods-in-java.html> 



@WebServlet
[@WebServlet注解（Servlet注解） (biancheng.net)](http://c.biancheng.net/servlet2/webservlet.html)



InitializingBean
afterPropertiesSet


[(4条消息) CompletableFuture详解~allOf_gqltt的博客-CSDN博客_completablefuture.allof](https://blog.csdn.net/listeningsea/article/details/123175964)





BeanFactory

InitializingBean

ApplicationContext
[(4条消息) 【Spring框架】我终于读懂了ApplicationContext（案例详解）_辰兮要努力的博客-CSDN博客_applicationcontext](https://blessing.blog.csdn.net/article/details/121258219?spm=1001.2101.3001.6661.1&utm_medium=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-121258219-blog-112687684.pc_relevant_3mothn_strategy_recovery&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-121258219-blog-112687684.pc_relevant_3mothn_strategy_recovery&utm_relevant_index=1)




importfreemarker.core.Environment;


package freemarker.template;
NacosAddress

FreeMarkers.format




Flywayflyway=Flyway.configure().dataSource(dataSource).locations(location).baselineOnMigrate(true).load();
flyway.migrate();


[Spring AOP基于注解的Around通知 - Spring AOP教程 (yiibai.com)](https://www.yiibai.com/spring_aop/annotation_around_advice.html)


message.setStartDeliverTime(delayTime);

producer.send(msg);

/**
*出错消息重试
*
*@parammessage
*@return
*/
public ActiondelayHandle(Messagemessage){





[MySQL :: MySQL 5.7 Reference Manual :: 13.2.5 INSERT Statement](https://dev.mysql.com/doc/refman/5.7/en/insert.html)



[RocketMq订阅与发送消息 - 简书 (jianshu.com)](https://www.jianshu.com/p/cb720a633d21)
[玩转 Spring boot 系列：（九）基于阿里云RocketMQ消息实战_李人的博客-CSDN博客](https://blog.csdn.net/qq_26465035/article/details/107456329)


[消息 (aliyun.com)](https://help.aliyun.com/document_detail/445281.html?spm=a2c4g.11186623.0.0.4f147e92O8okUU)


[Release Opened Defects - Boards (azure.com)](https://dev.azure.com/swissre/CHINAPLAT-IPTIACHINAUAT/_queries/query/5020a352-3203-4f40-bba4-6d9ec64b8af4/)



kubectl logs -f e-service-****  -n demo-eb >eb.log

From <https://teams.microsoft.com/multi-window/?agent=electron&version=23010505600> 











getAsBigDecimal



update(newLambdaUpdateWrapper<BillingRecord>().eq(BillingRecord::getBillingCode,oriInvoiceCode).eq(BillingRecord::getBillingNo,oriInvoiceNumber).set(BillingRecord::getStatus,2));


[Vue 项目中 main.js、App.vue、index.html、index.js 组件的作用_生化环材的博客-CSDN博客_vue中index.js作用](https://blog.csdn.net/qq_37126941/article/details/123292129)



PL-B013

.kube   config file

kubectl   delete delopment  pod


controllerAdvice
[@ControllerAdvice 的介绍及三种用法_Ethan.Han的博客-CSDN博客_controlleradvice](https://blog.csdn.net/qq_36829919/article/details/101210250)

[Vue项目目录结构及启动流程分析 - 掘金 (juejin.cn)](https://juejin.cn/post/6854573213146578952)



[springboot+vue_springboot vue_qq_48602526的博客-CSDN博客](https://blog.csdn.net/qq_48602526/article/details/127880266)

[ChatGPT (forchange.cn)](https://chat.forchange.cn/)

您可以在网上搜索关于Java微服务的资料，也可以参考一些书籍，如《Java微服务实战》、《微服务架构：从设计到部署》等。此外，您还可以参加一些在线课程，如Udemy上的《Java微服务：从入门到实践》等。

怎么学习java 微服务，可以提供学习资料链接吗

可以，我可以提供一些学习Java微服务的资源链接： 1.https://www.baeldung.com/java-microservices 2.https://www.tutorialspoint.com/microservices/index.htm 3.https://www.javatpoint.com/microservices-tutorial 4.https://www.edureka.co/blog/microservices-tutorial/ 5.https://www.udemy.com/course/microservices-with-spring-boot-and-spring-cloud/

From <https://chat.forchange.cn/> 





[Nacos支持三种部署模式](https://nacos.io/zh-cn/docs/deployment.html)


商品规则里面校验

https://nacos.io/zh-cn/docs/quick-start.html




商品校验规则要判断新老产品校验。
产品工厂里面。

抽取出来




[Channel Api (iptiqtap.com)](https://openplatform-test.iptiqtap.com/#/docs/channel-api)


[Docker & Docker Compose简介 - Overview (azure.com)](https://dev.azure.com/swissre/CHINAPLAT-IPTIQCHINA/_wiki/wikis/CHINAPLAT-IPTIQCHINA.wiki/96215/Docker-Docker-Compose%E7%AE%80%E4%BB%8B)

6@319#yU4399663344



[maven常用命令大全(附详细解释) - 翘中之楚 - 博客园 (cnblogs.com)](https://www.cnblogs.com/lemperor/p/16944814.html)




1.常用打包命令
mvn clean package -Dmaven.test.skip=true -- 跳过单测打包
mvn clean install -Dmaven.test.skip=true -- 跳过单测打包，并把打好的包上传到本地仓库
mvn clean deploy -Dmaven.test.skip=true -- 跳过单测打包，并把打好的包上传到远程仓库
2.[maven](https://so.csdn.net/so/search?q=maven&spm=1001.2101.3001.7020)命令
mvn -v //查看版本
mvn archetype:create //创建 Maven 项目
mvn compile //编译源代码
mvn test-compile //编译测试代码
mvn test //运行应用程序中的单元测试
mvn site //生成项目相关信息的网站
mvn package //依据项目生成 jar 文件
mvn install //在本地 Repository 中安装 jar
mvn -Dmaven.test.skip=true //忽略测试文档编译
mvn clean //清除目标目录中的生成结果
mvn clean compile //将.java类编译为.class文件
mvn clean package //进行打包
mvn clean test //执行单元测试
mvn clean deploy //部署到版本仓库
mvn clean install //使其他项目使用这个jar,会安装到maven本地仓库中
mvn archetype:generate //创建项目架构
mvn dependency:list //查看已解析依赖
mvn dependency:tree com.xx.xxx //看到依赖树
mvn dependency:analyze //查看依赖的工具
mvn help:system //从中央仓库下载文件至本地仓库
mvn help:active-profiles //查看当前激活的profiles
mvn help:all-profiles //查看所有profiles
mvn help:effective -pom //查看完整的pom信息
3.注意
maven 命令要在IDEA的Terminal窗口执行
执行maven命令需要当前目录有pom依赖，可以用cd命令切换目录
4.打包时注意：
当mvn仓库里缺少jar包，同时又从中央仓库自动下载不下来的时候，就需要自己下载jar包然后放仓库里了，
但是有时候只是简单的把jar和source放仓库的文件夹下，并不管用，这个时候你可以用命令把jar把打进去：
mvn install:install-file -Dfile=D:\xxx.jar -DgroupId=commons-dbcp -DartifactId= commons-dbcp -Dversion= 1.4 -Dpackaging=jar
-Dfile 是存在本地磁盘里jar 的路径，后面的就不用说了吧！install:install-file 看清楚了！！！这个-file跟install是连着的。
mvn dependency:tree命令解决jar包冲突
当项目出现jar包冲突时,用命令mvn dependency:tree 查看依赖情况
mvn dependency:tree 查看依赖树,查看包结构间的依赖
mvn dependency:tree >d:/tmp 把结果输出到文件，
然后再pom.xml文件里排除掉冲突的jar包

From <https://www.cnblogs.com/lemperor/p/16944814.html> 


[GitHub - Snailclimb/JavaGuide: 「Java学习+面试指南」一份涵盖大部分 Java 程序员所需要掌握的核心知识。准备 Java 面试，首选 JavaGuide！](https://github.com/Snailclimb/JavaGuide)








[(5条消息) kubernetes常用命令整理_字菁悠心的博客-CSDN博客](https://blog.csdn.net/qq_33313357/article/details/123274532)




[Kotlin 教程 | 菜鸟教程 (runoob.com)](https://www.runoob.com/kotlin/kotlin-tutorial.html)


[枚举类 - 廖雪峰的官方网站 (liaoxuefeng.com)](https://www.liaoxuefeng.com/wiki/1252599548343744/1260473188087424)

一般减少上下文切换的方法有：无锁并发编程、CAS 算法、使用协程等。

From <https://github.com/CoderLeixiaoshuai/java-eight-part/blob/master/docs/java/juc/%E5%8D%81%E5%BC%A0%E5%9B%BE%E5%91%8A%E8%AF%89%E4%BD%A0%E5%A4%9A%E7%BA%BF%E7%A8%8B%E9%82%A3%E4%BA%9B%E7%A0%B4%E4%BA%8B.md> 

[GitHub - Jackson0714/PassJava-Platform: 一款面试刷题的 Spring Cloud 开源系统。零碎时间利用小程序查看常见面试题，夯实Java基础。 该项目可以教会你如何搭建SpringBoot项目，Spring Cloud项目。 采用流行的技术，如 SpringBoot、MyBatis、Redis、 MySql、 MongoDB、 RabbitMQ、Elasticsearch，采用Docker容器化部署。](https://github.com/Jackson0714/PassJava-Platform)

[Pipelines - Run 20230306.7 (azure.com)](https://dev.azure.com/swissre/CHINAPLAT-IPTIQCHINA/_build/results?buildId=5632557&view=results)


现在面试，一般都会聊聊[分布式系统](https://so.csdn.net/so/search?q=%E5%88%86%E5%B8%83%E5%BC%8F%E7%B3%BB%E7%BB%9F&spm=1001.2101.3001.7020)这块的东西。通常面试官都会从服务框架（Spring Cloud、Dubbo）聊起，一路聊到分布式事务、分布式锁、ZooKeeper等知识。

From <https://blog.csdn.net/a1036645146/article/details/116192950> 





[分布式锁中的王者方案-Redisson - 悟空聊架构 - 博客园 (cnblogs.com)](https://www.cnblogs.com/jackson0714/p/redisson.html)
[GitHub - CoderLeixiaoshuai/java-eight-part: 『Java八股文』Java面试套路，Java进阶学习，打破内卷拿大厂Offer，升职加薪！](https://github.com/CoderLeixiaoshuai/java-eight-part)

rocketMQ 重复订阅问题

[悟空聊架构 的个人主页 - 动态 - 掘金 (juejin.cn)](https://juejin.cn/user/3773179639893229)



这种情况下，会存在如下问题：
• 如果需要添加鉴权功能，则需要对每个微服务进行改造。
• 如果需要对流量进行控制，则需要对每个微服务进行改造。
• 跨域问题，需要对每个微服务进行改造。

From <https://juejin.cn/post/7155324185290473485> 


[深入理解 Spring Cloud Gateway 的原理 - 掘金 (juejin.cn)](https://juejin.cn/post/7155324185290473485)
客户端：你没有赚差价吧？
API 网关：我可能会加些请求头、做下认证、鉴权、限流等。

From <https://juejin.cn/post/7155324185290473485> 





[(5条消息) 专题四 Redis分布式锁中——Redission_v_BinWei_v的博客-CSDN博客](https://blog.csdn.net/ohwang/article/details/125038268)

[7000 字 | 32 图 | 手摸手 Spring Cloud Gateway + JWT 实现登录认证 (qq.com)](https://mp.weixin.qq.com/s?__biz=MzAwMjI0ODk0NA==&mid=2451964689&idx=1&sn=0f880ba89c076db72ea0812f3268cc37&chksm=8d1ffa8eba68739876227434d3c343c151337db87008923ae6e3f505cbb00d020eb32154ebc9&scene=178&cur_album_id=2083392961806925826#rd)

// 10秒钟以后自动解锁
// 无需调用unlock方法手动解锁
rwlock.readLock().lock(10, TimeUnit.SECONDS);
// 或
rwlock.writeLock().lock(10, TimeUnit.SECONDS);

// 尝试加锁，最多等待100秒，上锁以后10秒自动解锁
boolean res = rwlock.readLock().tryLock(100, 10, TimeUnit.SECONDS);
// 或
boolean res = rwlock.writeLock().tryLock(100, 10, TimeUnit.SECONDS);
...
lock.unlock();





他分布式锁：
	• 公平锁（Fair Lock）
	• 联锁（MultiLock）
	• 红锁（RedLock）
	• 读写锁（ReadWriteLock）
	• 可过期性信号量（PermitExpirableSemaphore）
	• 闭锁（CountDownLatch）

From <https://blog.csdn.net/ohwang/article/details/125038268> 


[(5条消息) 理解RocketMQ消息发布与订阅_rocketmq订阅_我回家吃饭了的博客-CSDN博客](https://blog.csdn.net/weixin_46164384/article/details/122698198)




[什么是单点登录（SSO） - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/66037342?utm_source=qzone)