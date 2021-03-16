
### 分布式锁
application.yml配置：
```
#redis
spring.redis.database = 0
spring.redis.lettuce.pool.max-wait = 5000ms
spring.redis.lettuce.pool.maxActive = 20
spring.redis.lettuce.pool.maxIdle = 8
spring.redis.lettuce.pool.minIdle = 1
spring.redis.host = localhost
spring.redis.port = 6379
spring.redis.password = admin
spring.redis.ssl = false
spring.redis.timeout = 3000ms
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