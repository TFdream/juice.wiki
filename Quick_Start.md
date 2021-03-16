首先，添加juice-spring-boot-starter依赖：
```
<dependency>
    <groupId>io.infinityclub</groupId>
    <artifactId>juice-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

### 1、分布式锁
application.yml增加redis配置：
```
# redis
spring:
  redis:
    database: 0
    host: localhost
    password: admin
    port: 6379
    ssl: false
    lettuce:
      pool:
        max-wait: 5000ms
        maxActive: 20
        maxIdle: 8
        minIdle: 1
    timeout: 3000ms
```

代码示例：
```
    @Resource
    private DistributedLockClient distributedLockClient;

    public ResponseDTO generateBill(BillGenerationMgtParamDTO paramDTO) {
        Date now = new Date();
        Long loginUserId = paramDTO.getUserId();
        //全局加锁
        String lockKey = ConsumerBillConstant.getGenerateBillLockKey(loginUserId);
        DistributedLock lock = distributedLockClient.getLock(lockKey);
        boolean lockSuccess = lock.tryLock(-1, 5, TimeUnit.MINUTES);
        if (!lockSuccess) {
            LOG.info("订单管理-生成账单, loginUserId:{} 加锁失败:{}", loginUserId, lockKey);
            return ResponseDTO.invalidParam("加锁失败");
        }

        try {
            //业务逻辑代码

        } finally {
            lock.unlock();
        }
        return ResponseDTO.systemError();
    }
```

### 2、限流器
```
/**
 * @author Ricky Fung
 */
public class AppTest {

    private RateLimiter semaphoreBasedRateLimiter;
    private AtomicRateLimiter atomicRateLimiter;
    private RedisRateLimiter redisRateLimiter;

    @Before
    public void setUp() {
        RateLimiterConfig rateLimiterConfig = RateLimiterConfig.custom()
                .limitForPeriod(20)
                .limitRefreshPeriod(Duration.ofMillis(1000))
                .timeoutDuration(Duration.ofSeconds(3))
                .build();
        semaphoreBasedRateLimiter = new SemaphoreBasedRateLimiter("semaphoreBased",
                rateLimiterConfig);
        atomicRateLimiter = new AtomicRateLimiter("atomicBased", rateLimiterConfig);
        redisRateLimiter = new RedisRateLimiter("", rateLimiterConfig);
    }
}
```

在业务代码调用之前：
```
    public ResultDTO secKill() {
        boolean success = redisRateLimiter.tryAcquire();
        if (!success) {
            return ResultDTO.invalidParam("业务繁忙");
        }
        //正常业务处理
        ......

        return ResultDTO.ok();
    }
```

### 3、分布式链路追踪
application.yml增加如下配置：
```
# tracing
juice.tracing.enable = true
juice.tracing.pathPatterns = /api/*
```

应用启动后，juice-spring-boot-starter会自动注入```juice.tracing.filter.TracingFilter```，接口响应头会出现 ``` X-TraceId ```。

如果希望RestTemplate发送请求时自动携带traceId和spanId，可以在RestTemplate上加上```@DistributedTracing```，如下：
```
import juice.tracing.annotation.DistributedTracing;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.SimpleClientHttpRequestFactory;
import org.springframework.web.client.RestTemplate;

@Configuration
public class RestTemplateConfig {

    @DistributedTracing
    @Bean
    public RestTemplate restTemplate() {
        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        factory.setReadTimeout(30000);//单位为ms
        factory.setConnectTimeout(20000);//单位为ms

        return new RestTemplate(factory);
    }

}
```

