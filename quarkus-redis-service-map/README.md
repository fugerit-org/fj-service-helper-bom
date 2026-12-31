# Quarkus Redis Service Map

`SimpleServiceMap` implementation based on `quarkus-redis-client` (Quarkus 3+).

## Maven Dependency

Import `fj-service-helper-bom` in `<dependencyManagement>`, then add:

```xml
<dependency>
    <groupId>org.fugerit.java</groupId>
    <artifactId>quarkus-redis-service-map</artifactId>
</dependency>
```

## Usage

`SimpleServiceMapRedisDefault` implements `org.fugerit.java.dsb.attributes.SimpleServiceMap` using an injected Quarkus `RedisDataSource` and stores string values with a configurable TTL (`cache.ttl-ms`, default `600000` ms / 10 minutes):

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Default;
import org.fugerit.java.dsb.attributes.SimpleServiceMap;
import org.fugerit.java.dsb.attributes.redis.SimpleServiceMapRedisDefault;

@ApplicationScoped
@Default
public class SessionRedis extends SimpleServiceMapRedisDefault implements SimpleServiceMap {
}
```

See [fj-service-helper-demo](../fj-service-helper-demo/README.md) for a working Quarkus example.
