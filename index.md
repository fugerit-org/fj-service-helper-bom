---
layout: default
title: Fugerit Service Helper BOM
---

# Fugerit Service Helper BOM

Helper project and Maven BOM for service component abstractions (configuration, MicroProfile REST models/mappers, data service storage, and Quarkus Redis helpers).

- [GitHub Repository](https://github.com/fugerit-org/fj-service-helper-bom)
- [Maven Central](https://central.sonatype.com/artifact/org.fugerit.java/fj-service-helper-bom)
- [Changelog](https://github.com/fugerit-org/fj-service-helper-bom/blob/main/CHANGELOG.md)

## Quick Start (Maven BOM)

Import the BOM in your `pom.xml` `<dependencyManagement>`:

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

## Modules

### Configuration

| Module | Description |
| --- | --- |
| [simple-config](simple-config/README.md) | Framework-agnostic key-value configuration API (`ConfigParams`, `ConfigParamsDefault`, `ConfigParamsLogger`, `ConfigParamsOverride`, `ConfigParamsHelper`, `SimpleConfigFacade`). |
| [simple-config-microprofile](simple-config-microprofile/README.md) | MicroProfile Config API implementation (`ConfigParamsMicroprofile`, `ConfigParamsMicroprofileLoose`, `ConfigProviderToProperties`, `SimpleConfigOverride`). |
| [simple-config-spring](simple-config-spring/README.md) | Spring `Environment` implementation (`ConfigParamsEnvironment`). |

### MicroProfile & REST Helpers

| Module | Description |
| --- | --- |
| [emp-service-model](emp-service-model/README.md) | Service model POJOs and helpers (`ServiceMessage`, `ServiceResponse`, `WAExHelper`). |
| [emp-exception-mapper](emp-exception-mapper/README.md) | Collection of MicroProfile `ExceptionMapper` implementations. |

### Data & Storage Abstractions

| Module | Description |
| --- | --- |
| [data-service-base](data-service-base/README.md) | Simple `load` / `save` data resource interface layer (`DataService`). |
| [data-service-jvfs](data-service-jvfs/README.md) | JVFS implementation for `DataService`. |
| [quarkus-redis-service-map](quarkus-redis-service-map/README.md) | `SimpleServiceMap` implementation based on Quarkus 3+ Redis Client. |

### Demo

| Module | Description |
| --- | --- |
| [fj-service-helper-demo](fj-service-helper-demo/README.md) | Quarkus 3 demo application showcasing service helper modules. |
