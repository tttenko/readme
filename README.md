```java

/**
 * Проверяет завершение первоначальной загрузки при простое
 * Kafka-контейнера и повторяет незавершённые операции.
 *
 * Учитывает прогресс партиций, обработанных другими
 * экземплярами приложения.
 *
 * @param event событие простоя Kafka-контейнера
 */
override fun onApplicationEvent(event: ListenerContainerIdleEvent) {
    if (notified && failedOffsets.isEmpty() && expected.isNotEmpty() && !retry.get()) {
        return
    }

    val consumer = event.consumer ?: return
    val group = consumer.groupMetadata().groupId()

    if (BINDINGS.none {
            environment.getProperty("spring.cloud.stream.bindings.$it.group") == group
        }
    ) {
        return
    }

    if (expected.isEmpty()) {
        reportInitialLoad(consumer)
    } else if (!notified || retry.getAndSet(false)) {
        checkCompletion()
    }

    consumer.assignment()
        .filter { (group to it) in failedOffsets }
        .forEach { afterAck(consumer, group, it) }
}

```
