# Simple Config (`simple-config`)

[![Keep a Changelog v1.1.0 badge](https://img.shields.io/badge/changelog-Keep%20a%20Changelog%20v1.1.0-%23E05735)](https://github.com/fugerit-org/fj-service-helper-bom/blob/main/simple-config/CHANGELOG.md)

Lightweight, framework-agnostic key-value configuration API for Java services.

## Maven Dependency

Import `fj-service-helper-bom` in `<dependencyManagement>`:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.fugerit.java</groupId>
            <artifactId>fj-service-helper-bom</artifactId>
            <version>${fj-service-helper-version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Then add `simple-config`:

```xml
<dependency>
    <groupId>org.fugerit.java</groupId>
    <artifactId>simple-config</artifactId>
</dependency>
```

## Core API (`ConfigParams` & `ConfigParamsDefault`)

`ConfigParams` provides `getValue(String)` and `getOptionalValue(String)`, along with fluent decorators (`withDebugLog()`, `withInfoLog()`, and `withNamespace(String)`). `ConfigParamsDefault` backs `ConfigParams` with a `java.util.Properties` instance:

```java
import java.util.Optional;
import java.util.Properties;
import org.fugerit.java.simple.config.ConfigParams;
import org.fugerit.java.simple.config.ConfigParamsDefault;

Properties props = new Properties();
props.setProperty( "app.service.url", "https://example.org" );
props.setProperty( "app.service.timeout", "5000" );

ConfigParams config = new ConfigParamsDefault( props );
String url = config.getValue( "app.service.url" );
Optional<String> timeout = config.getOptionalValue( "app.service.timeout" );

// Scope lookups to a namespace prefix
ConfigParams serviceConfig = config.withNamespace( "app.service." );
String scopedUrl = serviceConfig.getValue( "url" ); // "https://example.org"

// Or pass the namespace directly to ConfigParamsDefault
ConfigParams prefixed = new ConfigParamsDefault( "app.service.", props );
```

## Logging Decorator (`ConfigParamsLogger`)

Wrap any `ConfigParams` instance to log property lookups using either the fluent helpers on `ConfigParams` or `ConfigParamsLogger` directly:

```java
import org.fugerit.java.simple.config.ConfigParams;
import org.fugerit.java.simple.config.ConfigParamsDefault;
import org.fugerit.java.simple.config.ConfigParamsLogger;

// Fluent helper (delegates to ConfigParamsLogger.wrapLogDebug)
ConfigParams logged = new ConfigParamsDefault( props ).withDebugLog();

// Static factory or custom BiConsumer<String, Object>
ConfigParams customLogged = new ConfigParamsLogger(
        new ConfigParamsDefault( props ),
        ( name, value ) -> System.out.println( name + " = " + value )
);
```

## Overriding Values (`ConfigParamsOverride`)

Layer an override `ConfigParams` on top of a base configuration. Keys present in the override take precedence; missing keys fall back to the wrapped instance:

```java
import java.util.Properties;
import org.fugerit.java.simple.config.ConfigParams;
import org.fugerit.java.simple.config.ConfigParamsDefault;
import org.fugerit.java.simple.config.ConfigParamsOverride;

Properties baseProps = new Properties();
baseProps.setProperty( "testconfig.param1", "value1" );
baseProps.setProperty( "testconfig.param2", "value2" );

Properties overrideProps = new Properties();
overrideProps.setProperty( "testconfig.param1", "override1" );

ConfigParams base = new ConfigParamsDefault( baseProps );
ConfigParams effective = new ConfigParamsOverride( base, new ConfigParamsDefault( overrideProps ) );

String p1 = effective.getValue( "testconfig.param1" ); // "override1"
String p2 = effective.getValue( "testconfig.param2" ); // "value2"
```

## Helper Utilities (`ConfigParamsHelper`)

`ConfigParamsHelper` provides static utilities for default/required resolution, stream loading from classpath or filesystem, and `Properties` namespace conversion:

```java
import java.io.IOException;
import java.io.InputStream;
import java.util.Properties;
import org.fugerit.java.simple.config.ConfigParams;
import org.fugerit.java.simple.config.ConfigParamsHelper;

// Optional lookup with default
String mode = ConfigParamsHelper.resolveOptional( config, "app.mode", "default" );

// Required lookup (throws ConfigRuntimeException if missing)
// Note: the current method name in the API is `resoveRequired`
String required = ConfigParamsHelper.resoveRequired( config, "app.service.url" );

// Resolve an InputStream from classpath (PATH_MODE_CL = "cl") or file (PATH_MODE_FILE = "file")
try ( InputStream is = ConfigParamsHelper.resolveStream(
        config,
        "app.config.path",
        "app.config.mode",
        "default-config.properties",
        ConfigParamsHelper.PATH_MODE_CL ) ) {
    // read stream
}

// Extract and optionally remap a namespace in java.util.Properties
Properties stripped = ConfigParamsHelper.convertFromNamespace( props, "app.service." );
Properties remapped = ConfigParamsHelper.convert( props, "app.service.", "client." );
```

## Configuring Components (`SimpleConfigurable` & `SimpleConfigFacade`)

Implement `SimpleConfigurable` on classes with a no-arg constructor and instantiate/configure them via `SimpleConfigFacade`:

```java
import org.fugerit.java.simple.config.ConfigParams;
import org.fugerit.java.simple.config.SimpleConfigFacade;
import org.fugerit.java.simple.config.SimpleConfigurable;

public class MyService implements SimpleConfigurable {

    private String endpoint;

    @Override
    public void configure( ConfigParams configParams ) {
        this.endpoint = configParams.getValue( "app.service.url" );
    }

}

// Instantiate by class reference
MyService serviceByClass = SimpleConfigFacade.configure( MyService.class, config );

// Or instantiate by fully qualified class name (returns null if class is not found)
SimpleConfigurable serviceByName = SimpleConfigFacade.configure( MyService.class.getName(), config );
```
