```java
logging:
  level:
    ru.sber.prm.sdex.client.sbp.feign.FeignSbpClient: DEBUG

server:
  port: 8099
  error:
    include-stacktrace: never

spring:
  profiles:
    active: dev
  jpa:
    properties:
      hibernate:
        format_sql: true
    database: postgresql
    show-sql: false
    hibernate:
      ddl-auto: none
  #    open-in-view: false
  datasource:
    url: jdbc:postgresql://localhost:5431/sdex-adapter-db
    username: postgres
    password: postgres
  data:
    rest:
      detection-strategy: annotated

  cloud:
    function:
      definition: edasControlObjectConsumer;metaNsiItemConsumer;metaAiAgentConsumer

    stream:
      default-binder: kafka

      bindings:
        producer-out-0:
          destination: register-upload

        producer-out-1:
          destination: sdex_dataset_status

        edasControlObjectConsumer-in-0:
          destination: ${EDAS_CONTROL_OBJECT_TOPIC:pult.meta.edas.reply}
          group: ${EDAS_CONTROL_OBJECT_GROUP:prm-integr-edas}
          consumer:
            use-native-decoding: true
            max-attempts: 3

        metaNsiItemConsumer-in-0:
          destination: ${META_NSI_ITEM_TOPIC:pult.meta.nsi.reply}
          group: ${META_NSI_ITEM_GROUP:prm-integr-nsi}
          consumer:
            use-native-decoding: true
            max-attempts: 3

        metaAiAgentConsumer-in-0:
          destination: ${META_AI_AGENT_TOPIC:pult.meta.ai-agent.reply}
          group: ${META_AI_AGENT_GROUP:prm-integr-ai-agent}
          consumer:
            use-native-decoding: true
            max-attempts: 3

      memory:
        binder:
          worker-pool-size: -1
          queue-size: 2048

      kafka:
        binder:
          brokers: ${KAFKA_BROKERS:localhost:29094}
          configuration:
            key:
              serializer: org.apache.kafka.common.serialization.StringSerializer
              deserializer: org.apache.kafka.common.serialization.StringDeserializer
            value:
              serializer: org.apache.kafka.common.serialization.ByteArraySerializer
              deserializer: org.apache.kafka.common.serialization.ByteArrayDeserializer
            auto:
              offset:
                reset: earliest

        bindings:
          edasControlObjectConsumer-in-0:
            consumer:
              ack-mode: RECORD

          metaNsiItemConsumer-in-0:
            consumer:
              ack-mode: RECORD

          metaAiAgentConsumer-in-0:
            consumer:
              ack-mode: RECORD

liquibase:
  enabled: false
  change-log: classpath:/db/changelog.xml
  contexts: dev

springdoc:
  packages-to-scan: ru.sber.prm.sdex.controller
  swagger-ui:
    path: /swagger-ui/
    tags-sorter: alpha

sdex-adapter:
  errors:
    source: message

job:
  default-lock-at-most-for: PT30M
  process-data:
    cron: 0/20 * * * * *
    lock-at-least-for: PT10S
    lock-at-most-for: PT20S
  process-status-upload:
    cron: 0/10 * * * * *
    lock-at-least-for: PT10S
    lock-at-most-for: PT20S

sber-dex:
  key-store:
    jks-path: sdex-dev-keystore.jks
    jks-password: qwerty123
  base-url: https://test
  authenticate-reseller:
    grant-type: client_credentials
    client-id-download: client-client-download-id
    client-secret-download: test-client-download-secret
    client_id_upload: client-client-upload-id
    client_secret_upload: test-client-upload-secret
    scope: openid
  authentication:
    base-url: https://test
  execute-confirm-enabled: false
  reverse-upload:
    max-upload-size: 10000
    temp-path-directory: reverse-upload

sbp:
  base-url: http://prm.sbermock.sigma.sbrf.ru.

oss:
  base-url: http://prm.sbermock.sigma.sbrf.ru

compliance:
  base-url: http://prm.sbermock.sigma.sbrf.ru

subsystems:
  prm-billing:
    base-url: http://localhost:8090
  prm-privilege:
    base-url: http://localhost:9498
  prm-auth:
    authentication:
      app-name: test-app-name
      app-code: test-app-code
    base-url: http://localhost:8095
  bi-backend:
    base-url: http://localhost:8090
  prm-ai-backend:
    base-url: ${PRM_AI_BACKEND_URL:http://localhost:8084}
  processing-batch-size: 1000

executor:
  process-data-executor-threads-amount: 5

feign:
  compression:
    response:
      enabled: true

prm:
  file:
    validation:
      enable: true
    storage:
      enabled: true
      encrypt:
        keystore-location: aes-keystore.jck
        keystore-password: mystorepass
        key-alias: jceksaes
        key-password: mykeypass
      s3:
        enabled: false
        #        enableV2: true
        #        endpoint: http://localhost:9000
        #        access-key: minioadmin
        #        secret-key: minioadmin
        #        bucket-name: prm-integr
      local:
        path: "${java.io.tmpdir}/prm-sdex-adapter-storage"
  common:
    message-provider:
      enabled: true
  auth:
    not-protected-urls:
      - "/internal/**"
      - "/swagger-ui/**"
      - "/v3/api-docs/**"
      - "/error"
  audit:
    enabled: true
    scheduler:
      lock:
        enabled: true
        at-least-for: PT10S
        at-most-for: PT20S
  email:
    service-url: "http://localhost:8080"
    bi-file-delivery-error-recipients: [ "elvsokolova@sberbank.ru", "YGZorina@sberbank.ru" ]
    billing-file-delivery-error-recipients: [ "YVlAksenova@sberbank.ru", "YGElagina@sberbank.ru" ]
    privilege-file-delivery-error-recipients: [ "elvsokolova@sberbank.ru", "YGZorina@sberbank.ru" ]

ts-audit:
  enabled: true
  metamodelVersion: 1
  metamodelModule: prm-sdex-adapter
  audit:
    proxy:
      url: http://localhost:2020
      nodeId: local

jira:
  base-url: http://prm.sbermock.sigma.sbrf.ru
  username: username
  password: password
```
