## 限流算法

## 限流实现
juice框架提供了多种限流方式，参见```juice-ratelimiter```模块，提供3种开箱即用限流方案：
* SemaphoreBasedRateLimiter（单机版限流，基于java Semaphore）；
* RedisRateLimiter（令牌桶算法实现）；
* RedisConcurrentRateLimiter（控制全局请求并发量）。


## 使用教程
首先，pom.xml添加juice-spring-boot-starter依赖:
```
<dependency>
    <groupId>io.infinityclub</groupId>
    <artifactId>juice-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

application.yml增加redis配置:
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


```juice-spring-boot-starter```会自动装配```juice-ratelimiter```模块并向Spring容器中注入``` RedisRateLimiter``` 和 ```RedisConcurrentRateLimiter```，开发直接使用这2个类即可，代码如下：

```
import juice.contracts.ResultDTO;
import juice.ratelimiter.internal.RedisRateLimiter;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.Resource;

/**
 * 商品秒杀 【接口限流示例】
 * @author Ricky Fung
 */
@RestController
@RequestMapping("/api/sec-kill")
public class SecKillController {
    private final Logger LOG = LoggerFactory.getLogger(this.getClass());

    @Resource
    private RedisRateLimiter redisRateLimiter;

    @GetMapping("/submit")
    public ResultDTO submit(@RequestParam("productId") Integer productId) {
        boolean success = redisRateLimiter.tryAcquire();
        if (!success) {
            LOG.info("商品秒杀-提交请求, productId:{} 超出最大处理能力", productId);
            return ResultDTO.invalidParam("服务忙......");
        }
        //业务逻辑处理
        
        LOG.info("商品秒杀-提交请求, productId:{} 秒杀成功", productId);
        return ResultDTO.ok();
    }
}
```
