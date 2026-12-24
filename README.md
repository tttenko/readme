```java
<zonky-embedded-database-spring.version>2.8.0</zonky-embedded-database-spring.version>
<zonky.embedded-postgres.version>2.1.0</zonky.embedded-postgres.version>

<dependency>
    <groupId>io.zonky.test</groupId>
    <artifactId>embedded-database-spring-test</artifactId>
    <version>${zonky-embedded-database-spring.version}</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>io.zonky.test</groupId>
    <artifactId>embedded-postgres</artifactId>
    <version>${zonky.embedded-postgres.version}</version>
    <scope>test</scope>
</dependency>

spring:
  cloud:
    kubernetes:
      enabled: false

  datasource:
    driver-class-name: org.postgresql.Driver

  jpa:
    database: postgresql
    show-sql: false
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        format_sql: true

  liquibase:
    enabled: true
    change-log: classpath:/db/changelog.xml
    contexts: dev

  sql:
    init:
      mode: never

liquibase:
  enabled: false

logging:
  level:
    liquibase: INFO
    io.zonky.test: INFO
    org.hibernate: WARN



package ru.sber.prm.sdex.integration.meta

import org.springframework.boot.autoconfigure.AutoConfigurationPackage
import org.springframework.context.annotation.Configuration
import org.springframework.context.annotation.Profile

/**
 * Конфигурация интеграционных тестов META.
 *
 * Обеспечивает обнаружение JPA-сущностей и репозиториев
 * без запуска основного контекста приложения.
 */
@Configuration(proxyBeanMethods = false)
@Profile("meta-integration-test")
@AutoConfigurationPackage(basePackages = ["ru.sber.prm.sdex"])
class MetaIntegrationTestConfig

import io.zonky.test.db.AutoConfigureEmbeddedDatabase
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest
import org.springframework.test.context.ActiveProfiles
import org.springframework.test.context.ContextConfiguration

/**
 * Базовый класс интеграционных тестов META.
 *
 * Использует изолированный экземпляр PostgreSQL.
 * Схема базы данных создаётся миграциями Liquibase.
 * Изменения данных откатываются после каждого теста.
 */
@DataJpaTest(
    properties = [
        "spring.datasource.url=jdbc:postgresql://127.0.0.1:1/meta_test",
        "spring.datasource.username=test",
        "spring.datasource.password=test"
    ],
    showSql = false
)
@ActiveProfiles("meta-integration-test")
@ContextConfiguration(classes = [MetaIntegrationTestConfig::class])
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@AutoConfigureEmbeddedDatabase(
    provider = AutoConfigureEmbeddedDatabase.DatabaseProvider.EMBEDDED,
    type = AutoConfigureEmbeddedDatabase.DatabaseType.POSTGRES,
    replace = AutoConfigureEmbeddedDatabase.Replace.ANY
)
abstract class AbstractMetaIntegrationTest



```
