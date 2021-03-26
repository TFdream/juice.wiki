分布式链路追踪示例。

### 1.添加依赖
首先，添加juice-spring-boot-starter依赖：
```
<dependency>
    <groupId>io.infinityclub</groupId>
    <artifactId>juice-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

### 2.application.yml
application.yml增加如下配置：
```
# juice
juice:
  tracing:
    enable: true
    pathPatterns: /api/*
```

应用启动后，juice-spring-boot-starter会自动注入juice.tracing.filter.TracingFilter，接口响应头会出现 ```X-TraceId```。

如果希望RestTemplate发送请求时自动携带traceId和spanId，可以在RestTemplate上加上@DistributedTracing，如下：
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

