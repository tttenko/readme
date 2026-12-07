```java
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
            auto-startup: ${META_KAFKA_CONSUMERS_ENABLED:false}
            use-native-decoding: true
            max-attempts: 3

        metaNsiItemConsumer-in-0:
          destination: ${META_NSI_ITEM_TOPIC:pult.meta.nsi.reply}
          group: ${META_NSI_ITEM_GROUP:prm-integr-nsi}
          consumer:
            auto-startup: ${META_KAFKA_CONSUMERS_ENABLED:false}
            use-native-decoding: true
            max-attempts: 3

        metaAiAgentConsumer-in-0:
          destination: ${META_AI_AGENT_TOPIC:pult.meta.ai-agent.reply}
          group: ${META_AI_AGENT_GROUP:prm-integr-ai-agent}
          consumer:
            auto-startup: ${META_KAFKA_CONSUMERS_ENABLED:false}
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




```
