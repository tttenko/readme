```java

SERVER_PORT: 8084
ACTIVE_PROFILE: dev
MAX_FILE_SIZE: 50MB
MAX_REQUEST_SIZE: 50MB
LIQUIBASE_ENABLED: false

# Подключение к DEV БД
DB_HOST: tsldd-prmai0001.cloud.delta.sbrf.ru
DB_PORT: 5433
DB_NAME: prm_ai_db
DB_USERNAME: prm_ai
DB_PASSWORD: 'Uz;5O:eGm9cC~p:gtP^9|T-Jg'

SHOW_SQL: false
FORMAT_SQL: false
BATCH_SIZE: 1000

# Настройки аудита
AT_LEAST_FOR: PT10S
AT_MOST_FOR: PT20S
AUDIT_ENABLED: true
AUDIT_URL: http://localhost:2020
AUDIT_NODE_ID: local
AUDIT_METAMODEL_VERSION_ENABLED: 1
AUDIT_METAMODEL_VERSION_MODULE: ai-backend

# Интеграции с модулями
REFERENCES_URL: http://localhost:8383
AUTH_URL: http://prm-auth-backend-prm-core-dev.apps.a0f26f23.k8s.delta.sbrf.ru
AUTH_INTROSPECT_ENABLED: true
AUTH_API_KEY: prm-ai-backend
AUTH_API_CODE: vasya
EMAIL_URL: http://localhost:8080
INTEGR_URL: http://prm-integr-prm-core-dev.apps.a0f26f23.k8s.delta.sbrf.ru
SIGMA_JIRA_URL: https://atlassianstack.sigma.sbrf.ru/jirasilver/browse/
DELTA_JIRA_URL: https://jira.delta.sbrf.ru/browse/

# Retry
RETRY_MAX_ATTEMPTS: 3
RETRY_DELAY: 5000
RETRY_MULTIPLIER: 2.0

# Синхронизация с Jira
JIRA_SYNC_CRON: "0 */5 * * * *"
JIRA_SYNC_UPDATE_CRON: "-"
FROM_JIRA_NEW_CRON: "0 0 0 1 */2 *"
FROM_JIRA_UPDATE_CRON: "0 0 0 * * *"
JIRA_SYNC_AT_LEAST_FOR: PT10S
JIRA_SYNC_AT_MOST_FOR: PT20S
JIRA_SYNC_ERRORS_MAX_COUNT: 10
JIRA_SYNC_500_MAX_COUNT: 5
JIRA_SYNC_429_INTERVAL: 1
SCHEDULER_LOCK_ENABLED: true

METRICS_VALUES_TRANSFER_ENABLED: true
METRICS_VALUES_TRANSFER_CRON: "0 0 1 1 * *"
METRICS_VALUES_TRANSFER_LOCK_AT_LEAST_FOR: PT1S
METRICS_VALUES_TRANSFER_LOCK_AT_MOST_FOR: PT30M

METRIC_REAPPLICABILITY_CRON: "0 0 1 1 * *"
METRIC_REAPPLICABILITY_LOCK_AT_LEAST_FOR: PT1S
METRIC_REAPPLICABILITY_LOCK_AT_MOST_FOR: PT30M

PULT_SUPPORT_BOX: "pult_support@sber.ru"
LINK_TO_PORTAL: "https://pult.sber.ru/"

META_AGENT_URL_TEMPLATE: "https://metaift.sberbank.ru/unity/registries/ai-agents/{id}"

initiative-deviations:
  current-period-metrics-deadline-day: ${CURRENT_PERIOD_METRICS_DEADLINE:15}

  rules:
    STAGE_DEADLINE_EXPIRED:
      enabled: true
      priority: 1
      description: "Нарушен дедлайн этапа"
      title: "Изменить сроки"

    CURRENT_PERIOD_METRICS_NOT_FILLED:
      enabled: true
      priority: 2
      description: "Внесите метрики за текущий период"
      title: "Внести"

    STAGE_DEADLINES_NOT_FILLED:
      enabled: true
      priority: 3
      description: "Укажите дедлайны этапов"
      title: "Указать"

    GIGAUSAGE_NOT_FILLED:
      enabled: true
      priority: 4
      description: "Добавьте GigaUsage"
      title: "Добавить"

    ENABLERS_NOT_FILLED:
      enabled: true
      priority: 5
      description: "Добавьте энейблеры"
      title: "Добавить"

    STAGE_DEADLINE_TODAY:
      enabled: true
      priority: 6
      description: "Сегодня дедлайн этапа"
      title: "Проверить статус"

    STAGE_DEADLINE_TOMORROW:
      enabled: true
      priority: 7
      description: "Завтра дедлайн этапа"
      title: "Проверить статус"

    STAGE_DEADLINE_IN_2_DAYS:
      enabled: true
      priority: 8
      description: "Через 2 дня дедлайн этапа"
      title: "Проверить статус"

    STAGE_DEADLINE_IN_3_DAYS:
      enabled: true
      priority: 9
      description: "Через 3 дня дедлайн этапа"
      title: "Проверить статус"

    AI_OBJECT_REQUIRED:
      enabled: true
      priority: 70
      description: "Добавьте LLM-решение или агента"
      title: "Добавить"

meta-ai-objects:
  deviations:
    enabled: true
    rules:
      AI_OBJECT_NAME_NOT_FILLED:
        enabled: true
        priority: 20
        title: "Не заполнено наименование"
        description: "Для агента или LLM-решения не указано наименование"

      AI_OBJECT_TYPE_NOT_FILLED:
        enabled: true
        priority: 30
        title: "Не указан тип"
        description: "Не указано, является объект агентом или LLM-решением"

meta:
  links:
    agent: ${META_AGENT_URL_TEMPLATE}

logging:
  level:
    ROOT: INFO

server:
  port: ${SERVER_PORT}
  error:
    include-stacktrace: never
  max-http-header-size: 20KB
  tomcat:
    relaxed-path-chars: "[,]"

springdoc:
  packages-to-scan: ru.sber.prm.controller
  enable-default-api-docs: false
  swagger-ui:
    tags-sorter: alpha
  override-with-generic-response: false

aib:
  config:
    errors-source: message
    default-locale: Ru
  openapi:
    title: АС SberPRM. ФП GenAi трансформация
    description: API микросервиса prm-ai-backend
    version: 1.0.0
    contact-name: Морозова Анастасия
    contact-email: AAlekseeMorozova@sberbank.ru
    doc-description: Документация Confluence
    doc-url: https://confluence.sberbank.ru/pages/viewpage.action?pageId=11791796119

spring:
  freemarker:
    check-template-location: false

  graphql:
    path: /api/v1/graphql
    graphiql:
      path: /api/v1/graphiql
      enabled: true

  profiles:
    active: ${ACTIVE_PROFILE}

  jpa:
    show-sql: ${SHOW_SQL}
    open-in-view: true
    database: postgresql
    properties:
      hibernate:
        type:
          json_format_mapper: jackson3
    hibernate:
      ddl-auto: none

  datasource:
    url: jdbc:postgresql://${DB_HOST}:${DB_PORT}/${DB_NAME}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

  banner:
    location: classpath:banner/banner.txt

  servlet:
    multipart:
      max-file-size: ${MAX_FILE_SIZE}
      max-request-size: ${MAX_REQUEST_SIZE}

  cloud:
    openfeign:
      client:
        config:
          internal-meta-service:
            connectTimeout: 1000
            readTimeout: 2000

prm:
  email:
    service-url: ${EMAIL_URL}
    link:
      link-to-portal-short: ${LINK_TO_PORTAL}
      pult-support-box: ${PULT_SUPPORT_BOX}

  common:
    message-provider:
      enabled: true
      locale: ru

  audit:
    enabled: false
    scheduler:
      lock:
        at-least-for: ${AT_LEAST_FOR}
        at-most-for: ${AT_MOST_FOR}

  file:
    validation:
      enable: true
      valid-types:
        - csv
        - png
        - jpg
        - jpeg
        - gif
        - svg
        - xml
        - mp4
      ai-agent-valid-types:
        - xlsx

  auth:
    not-protected-urls: ["/internal/**", "/swagger-ui/**", "/v3/api-docs"]

liquibase:
  change-log: classpath:/db/master-changelog.xml
  contexts: dev
  enabled: ${LIQUIBASE_ENABLED}

ts-audit:
  enabled: ${AUDIT_ENABLED}
  metamodelVersion: ${AUDIT_METAMODEL_VERSION_ENABLED}
  metamodelModule: ${AUDIT_METAMODEL_VERSION_MODULE}

  audit:
    proxy:
      url: ${AUDIT_URL}
      nodeId: ${AUDIT_NODE_ID}

  scheduled:
    cron: 0 * * * * *
    thread-count: 10
    row-limit: 200

prm-auth:
  introspect-integration-enabled: ${AUTH_INTROSPECT_ENABLED}
  base-url: ${AUTH_URL}

references:
  url: ${REFERENCES_URL}

rest:
  auth:
    api-key: ${AUTH_API_KEY}
    code: ${AUTH_API_CODE}
    url: ${AUTH_URL}

  integr:
    base-url: ${INTEGR_URL}

retry:
  maxAttempts: ${RETRY_MAX_ATTEMPTS}
  delay: ${RETRY_DELAY}
  multiplier: ${RETRY_MULTIPLIER}

scheduled:
  metric-reapplicability:
    cron: ${METRIC_REAPPLICABILITY_CRON}
    lock-at-least-for: ${METRIC_REAPPLICABILITY_LOCK_AT_LEAST_FOR}
    lock-at-most-for: ${METRIC_REAPPLICABILITY_LOCK_AT_MOST_FOR}

  jira-sync:
    sync-update-cron: ${JIRA_SYNC_UPDATE_CRON}
    cron: ${JIRA_SYNC_CRON}
    from-jira-new-cron: ${FROM_JIRA_NEW_CRON}
    from-jira-update-cron: ${FROM_JIRA_UPDATE_CRON}

    lock:
      enabled: ${SCHEDULER_LOCK_ENABLED}
      lock-at-least-for: ${JIRA_SYNC_AT_LEAST_FOR}
      lock-at-most-for: ${JIRA_SYNC_AT_MOST_FOR}
      initiativeErrorMaxCount: ${JIRA_SYNC_ERRORS_MAX_COUNT}
      error500MaxCount: ${JIRA_SYNC_500_MAX_COUNT}
      error429Interval: ${JIRA_SYNC_429_INTERVAL}

    sigma:
      url:
        prefix: ${SIGMA_JIRA_URL}

    delta:
      url:
        prefix: ${DELTA_JIRA_URL}

  metrics-values-transfer:
    enabled: ${METRICS_VALUES_TRANSFER_ENABLED}
    cron: ${METRICS_VALUES_TRANSFER_CRON}
    lock-at-least-for: ${METRICS_VALUES_TRANSFER_LOCK_AT_LEAST_FOR}
    lock-at-most-for: ${METRICS_VALUES_TRANSFER_LOCK_AT_MOST_FOR}

```
