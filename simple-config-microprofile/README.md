# Simple Config MicroProfile (`simple-config-microprofile`)

MicroProfile Config API implementation and helpers for [simple-config](../simple-config/README.md).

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

Then add `simple-config-microprofile` (a MicroProfile Config runtime, such as SmallRye Config / Quarkus, is expected at runtime):

```xml
<dependency>
    <groupId>org.fugerit.java</groupId>
    <artifactId>simple-config-microprofile</artifactId>
</dependency>
```

## `ConfigParamsMicroprofile` vs `ConfigParamsMicroprofileLoose`

Both classes implement `ConfigParams` on top of `org.eclipse.microprofile.config.Config` (defaulting to `ConfigProvider.getConfig()`):

- **`ConfigParamsMicroprofile` (strict):** `getValue(name)` delegates directly to `Config.getValue(name, String.class)`, which throws `NoSuchElementException` in standard MicroProfile Config runtimes when the property is missing.
- **`ConfigParamsMicroprofileLoose` (null-on-missing):** `getValue(name)` resolves via `Config.getOptionalValue(name, String.class)` and returns `null` when the property is not present.

```java
import java.util.Optional;
import org.eclipse.microprofile.config.Config;
import org.eclipse.microprofile.config.ConfigProvider;
import org.fugerit.java.simple.config.ConfigParams;
import org.fugerit.java.simple.config.microprofile.ConfigParamsMicroprofile;
import org.fugerit.java.simple.config.microprofile.ConfigParamsMicroprofileLoose;

// Strict lookup (delegates to ConfigProvider.getConfig())
ConfigParams strictConfig = new ConfigParamsMicroprofile();
String value1 = strictConfig.getValue( "testconfig.param1" );
Optional<String> value2 = strictConfig.getOptionalValue( "testconfig.param2" );

// Loose lookup (returns null instead of throwing when a key is missing)
ConfigParams looseConfig = new ConfigParamsMicroprofileLoose();
String value3 = looseConfig.getValue( "testconfig.param3" );
String missing = looseConfig.getValue( "testconfig.notPresent" ); // null

// Explicit Config instance and namespace prefix
Config mpConfig = ConfigProvider.getConfig();
ConfigParams custom = new ConfigParamsMicroprofileLoose( "testconfig.", mpConfig );
String param1 = custom.getValue( "param1" );
```

## Namespace Prefixing & `ConfigProviderToProperties`

You can scope lookups with `.withNamespace(...)` on any `ConfigParams`, or export MicroProfile `Config` entries into a `java.util.Properties` instance with `ConfigProviderToProperties`:

```java
import java.util.Properties;
import org.eclipse.microprofile.config.Config;
import org.eclipse.microprofile.config.ConfigProvider;
import org.fugerit.java.simple.config.ConfigParams;
import org.fugerit.java.simple.config.microprofile.ConfigParamsMicroprofileLoose;
import org.fugerit.java.simple.config.microprofile.helper.ConfigProviderToProperties;

// Namespace prefixing on ConfigParams
ConfigParams scoped = new ConfigParamsMicroprofileLoose()
        .withNamespace( "testconfig." )
        .withDebugLog();
String p1 = scoped.getValue( "param1" ); // reads "testconfig.param1"

// Export all properties from MicroProfile Config
Config mpConfig = ConfigProvider.getConfig();
Properties allProps = ConfigProviderToProperties.configToProperties( mpConfig );

// Filter by source namespace ("testconfig.") and remap to a new prefix ("newconfig.")
Properties remapped = ConfigProviderToProperties.configToProperties(
        mpConfig,
        "testconfig.",
        "newconfig."
);
// e.g. "testconfig.param2" -> "newconfig.param2"

// Silent mode (silent = true): skips properties that throw an exception on lookup
Properties silentProps = ConfigProviderToProperties.configToProperties(
        mpConfig,
        "testconfig.",
        "silent.",
        Boolean.TRUE
);
```

## Dev / Test Overrides (`SimpleConfigOverride`)

`SimpleConfigOverride` wraps a MicroProfile `Config` with a `Map<String, String>` of overrides and can register itself on `ConfigProviderResolver` for development or unit tests.

> **Note:** `SimpleConfigOverride` is intended for development and testing only.

```java
import java.util.HashMap;
import java.util.Map;
import org.eclipse.microprofile.config.Config;
import org.eclipse.microprofile.config.ConfigProvider;
import org.fugerit.java.simple.config.microprofile.helper.SimpleConfigOverride;

Map<String, String> overrides = new HashMap<>();
overrides.put( "testconfig.param1", "override-value1" );
overrides.put( "testconfig.extra", "extra-value" );

// Option 1: Wrap a specific Config instance
Config wrappedConfig = new SimpleConfigOverride( ConfigProvider.getConfig(), overrides );
String overridden = wrappedConfig.getValue( "testconfig.param1", String.class );

// Option 2: Install globally on ConfigProviderResolver for the current test JVM
SimpleConfigOverride.overrideConfig( overrides );
String globalOverridden = ConfigProvider.getConfig().getValue( "testconfig.param1", String.class );
```
