# fj-service-helper-bom

Helper project for service components abstraction

[![Keep a Changelog v1.1.0 badge](https://img.shields.io/badge/changelog-Keep%20a%20Changelog%20v1.1.0-%23E05735)](https://github.com/fugerit-org/fj-service-helper-bom/blob/main/CHANGELOG.md) 
[![Maven Central](https://img.shields.io/maven-central/v/org.fugerit.java/fj-service-helper-bom.svg)](https://central.sonatype.com/artifact/org.fugerit.java/fj-service-helper-bom)
[![license](https://img.shields.io/badge/License-Apache%20License%202.0-teal.svg)](https://opensource.org/licenses/Apache-2.0)
[![code of conduct](https://img.shields.io/badge/conduct-Contributor%20Covenant-purple.svg)](https://github.com/fugerit-org/fj-universe/blob/main/CODE_OF_CONDUCT.md)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=fugerit-org_fj-service-helper-bom&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=fugerit-org_fj-service-helper-bom)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=fugerit-org_fj-service-helper-bom&metric=coverage)](https://sonarcloud.io/summary/new_code?id=fugerit-org_fj-service-helper-bom)

[![Java runtime version](https://img.shields.io/badge/run%20on-java%208+-%23113366.svg?style=for-the-badge&logo=openjdk&logoColor=white)](https://universe.fugerit.org/src/docs/versions/java8.html)
[![Java build version](https://img.shields.io/badge/build%20on-java%2017+-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)](https://universe.fugerit.org/src/docs/versions/java17.html)
[![Apache Maven](https://img.shields.io/badge/Apache%20Maven-3.9.0+-C71A36?style=for-the-badge&logo=Apache%20Maven&logoColor=white)](https://universe.fugerit.org/src/docs/versions/maven3_9.html)

To manage all modules versions, add to dependencyManagement : 

```xml
<dependency>
    <groupId>org.fugerit.java</groupId>
    <artifactId>fj-service-helper-bom</artifactId>
    <version>${fj-service-helper-version}</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>
```

This project is a wrapper for service component abstraction modules. Browse the documentation site on [GitHub Pages](https://fugerit-org.github.io/fj-service-helper-bom/).

## [simple-config](simple-config/README.md)

Simple configuration API for services.

## [simple-config-microprofile](simple-config-microprofile/README.md)

Simple configuration API implementation based on MicroProfile Config API.

## [simple-config-spring](simple-config-spring/README.md)

Simple configuration API implementation based on Spring `Environment`.

## [emp-service-model](emp-service-model/README.md)

Collection of service model POJOs and helpers (`ServiceMessage`, `ServiceResponse`, `WAExHelper`) for MicroProfile / Jakarta REST services.

## [emp-exception-mapper](emp-exception-mapper/README.md)

Collection of MicroProfile ExceptionMappers.

## [data-service-base](data-service-base/README.md)

Simple data resources load/save interface layer.

## [data-service-jvfs](data-service-jvfs/README.md)

JVFS implementation for data resources load/save interface layer.

## [quarkus-redis-service-map](quarkus-redis-service-map/README.md)

`SimpleServiceMap` implementation based on Quarkus 3+ Redis Client.

## [fj-service-helper-demo](fj-service-helper-demo/README.md)

Quarkus demo application for other modules.