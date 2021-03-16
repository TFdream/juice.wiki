首先，添加juice-spring-boot-starter依赖：
```
<dependency>
    <groupId>io.infinityclub</groupId>
    <artifactId>juice-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

### 1、分布式锁
application.yml增加如下配置：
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

### 2、分布式链路追踪
application.yml增加如下配置：
```
# tracing
juice.tracing.enable = true
juice.tracing.pathPatterns = /api/*
```

