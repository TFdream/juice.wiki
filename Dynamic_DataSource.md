动态数据源

### 1.添加依赖
首先，添加```juice-dynamic-datasource```依赖：
```
<dependency>
    <groupId>io.infinityclub</groupId>
    <artifactId>juice-dynamic-datasource</artifactId>
    <version>${juice.version}</version>
</dependency>

<dependency>
    <groupId>io.infinityclub</groupId>
    <artifactId>juice-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

### 2.数据源配置
application.yml增加如下配置：
```
spring:
  datasource:
    member:
      master:
        driver-class-name: com.mysql.cj.jdbc.Driver
        filters: mergeStat
        initial-size: 2
        max-active: 100
        max-wait: 20000
        min-evictable-idle-time-millis: 300000
        min-idle: 1
        name: member_master
        username: root2021
        password: root2021
        test-on-borrow: false
        test-on-return: false
        test-while-idle: true
        time-between-eviction-runs-millis: 60000
        type: com.alibaba.druid.pool.DruidDataSource
        url: jdbc:mysql://10.10.175.136:3306/member_master?useUnicode=true&characterEncoding=UTF-8&allowMultiQueries=true&useSSL=false&serverTimezone=GMT%2B8&zeroDateTimeBehavior=convertToNull
        validation-query: SELECT 'x'
      slave:
        driver-class-name: com.mysql.cj.jdbc.Driver
        filters: mergeStat
        initial-size: 2
        max-active: 100
        max-wait: 20000
        min-evictable-idle-time-millis: 300000
        min-idle: 1
        name: member_slave
        username: root2021
        password: root2021
        test-on-borrow: false
        test-on-return: false
        test-while-idle: true
        time-between-eviction-runs-millis: 60000
        type: com.alibaba.druid.pool.DruidDataSource
        url: jdbc:mysql://10.10.175.136:3306/member_slave?useUnicode=true&characterEncoding=UTF-8&allowMultiQueries=true&useSSL=false&serverTimezone=GMT%2B8&zeroDateTimeBehavior=convertToNull
        validation-query: SELECT 'x'
    product:
      master:
        driver-class-name: com.mysql.cj.jdbc.Driver
        filters: mergeStat
        initial-size: 2
        max-active: 100
        max-wait: 20000
        min-evictable-idle-time-millis: 300000
        min-idle: 1
        name: product_master
        username: root2021
        password: root2021
        test-on-borrow: false
        test-on-return: false
        test-while-idle: true
        time-between-eviction-runs-millis: 60000
        type: com.alibaba.druid.pool.DruidDataSource
        url: jdbc:mysql://10.10.175.136:3306/product_master?useUnicode=true&characterEncoding=UTF-8&allowMultiQueries=true&useSSL=false&serverTimezone=GMT%2B8&zeroDateTimeBehavior=convertToNull
        validation-query: SELECT 'x'
      slave:
        driver-class-name: com.mysql.cj.jdbc.Driver
        filters: mergeStat
        initial-size: 2
        max-active: 100
        max-wait: 20000
        min-evictable-idle-time-millis: 300000
        min-idle: 1
        name: product_slave
        username: root2021
        password: root2021
        test-on-borrow: false
        test-on-return: false
        test-while-idle: true
        time-between-eviction-runs-millis: 60000
        type: com.alibaba.druid.pool.DruidDataSource
        url: jdbc:mysql://10.10.175.136:3306/product_slave?useUnicode=true&characterEncoding=UTF-8&allowMultiQueries=true&useSSL=false&serverTimezone=GMT%2B8&zeroDateTimeBehavior=convertToNull
        validation-query: SELECT 'x'

# mybatis的相关配置
mybatis:
  mapper-locations: classpath*:mapper/**/*Mapper.xml
  type-aliases-package: juice.samples.storage.entity
  configLocation: classpath:mybatis/mybatis-config.xml

```

### 

