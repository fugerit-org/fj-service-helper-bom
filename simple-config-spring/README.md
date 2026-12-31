# Simple Config Spring (`simple-config-spring`)

Spring `Environment` implementation for [simple-config](../simple-config/README.md).

## Maven Dependency

```xml
<dependency>
    <groupId>org.fugerit.java</groupId>
    <artifactId>simple-config-spring</artifactId>
    <version>${fj-service-helper-version}</version>
</dependency>
```

`spring-boot-autoconfigure` is declared with `provided` scope; your Spring Boot application provides the Spring `Environment` at runtime.

## Usage (`ConfigParamsEnvironment`)

`ConfigParamsEnvironment` wraps `org.springframework.core.env.Environment` and optionally applies a namespace prefix:

```java
import java.util.Optional;
import org.fugerit.java.simple.config.ConfigParams;
import org.fugerit.java.simple.config.spring.ConfigParamsEnvironment;
import org.springframework.core.env.Environment;

Environment env = ...; // e.g. injected by Spring

ConfigParams config = new ConfigParamsEnvironment( env );
String value1 = config.getValue( "testconfig.param1" );
Optional<String> value2 = config.getOptionalValue( "testconfig.param2" );

// With a namespace prefix and debug logging
ConfigParams scoped = new ConfigParamsEnvironment( "testconfig.", env ).withDebugLog();
String scopedValue1 = scoped.getValue( "param1" ); // reads "testconfig.param1"
```

Example exposing `ConfigParams` as a Spring bean:

```java
import org.fugerit.java.simple.config.ConfigParams;
import org.fugerit.java.simple.config.spring.ConfigParamsEnvironment;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.env.Environment;

@Configuration
public class SimpleConfigConfiguration {

    @Bean
    public ConfigParams configParams( Environment environment ) {
        return new ConfigParamsEnvironment( environment );
    }

}
```
