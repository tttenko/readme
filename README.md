```java

// Замените класс целиком, оставив package и imports проекта.
@Service
class MetaIntegrationStorageService(
    private val metaIntegrationErrorRepository: MetaIntegrationErrorRepository,
    private val metaIntegrationPartitionStateRepository: MetaIntegrationPartitionStateRepository,
    private val objectMapper: ObjectMapper
) {

    /**
     * Сохраняет ошибку в отдельной транзакции до подтверждения Kafka offset.
     * В payload передаются только очищенные данные или null.
     *
     * При повторной регистрации ошибки обновляет существующую запись.
     */
    @Transactional(propagation = org.springframework.transaction.annotation.Propagation.REQUIRES_NEW)
    fun saveError(
        consumerName: String,
        topic: String,
        partition: Int,
        offset: Long,
        recordKey: String?,
        retryCount: Int,
        errorCode: String?,
        errorDescription: String,
        payload: ByteArray?
    ) {
        val rawPayload = payload?.let {
            objectMapper.createObjectNode()
                .put("rawBase64", Base64.getEncoder().encodeToString(it))
        }

        val existingError = metaIntegrationErrorRepository
            .findByConsumerNameAndTopicAndPartitionAndMessageOffset(
                consumerName = consumerName,
                topic = topic,
                partition = partition,
                messageOffset = offset
            )

        val error = existingError ?: MetaIntegrationErrorEntity(
            consumerName = consumerName,
            topic = topic,
            partition = partition,
            messageOffset = offset,
            errorDescription = errorDescription
        )

        error.recordKey = recordKey
        error.retryCount += retryCount
        error.errorCode = errorCode
        error.errorDescription = errorDescription
        error.payload = rawPayload
        error.status = MetaIntegrationErrorStatus.PENDING
        error.resolvedAt = null
        error.updatedAt = OffsetDateTime.now()

        metaIntegrationErrorRepository.save(error)
    }

    /**
     * Закрывает ранее зарегистрированную ошибку
     * при успешной повторной обработке Kafka-сообщения.
     */
    @Transactional
    fun markResolved(
        consumerName: String,
        topic: String,
        partition: Int,
        offset: Long
    ) {
        metaIntegrationErrorRepository.markResolved(
            consumerName = consumerName,
            topic = topic,
            partition = partition,
            messageOffset = offset,
            pendingStatus = MetaIntegrationErrorStatus.PENDING,
            resolvedStatus = MetaIntegrationErrorStatus.RESOLVED,
            resolvedAt = OffsetDateTime.now()
        )
    }

    /**
     * Регистрирует техническое состояние партиции.
     *
     * При повторном назначении партиции первоначальные границы
     * сохраняются, а подтвержденный offset актуализируется.
     */
    @Transactional
    fun initializePartition(
        consumerName: String,
        topic: String,
        partition: Int,
        initialStartOffset: Long,
        initialEndOffset: Long,
        committedOffset: Long?
    ) {
        val id = MetaIntegrationPartitionStateId(
            consumerName = consumerName,
            topic = topic,
            partition = partition
        )

        val state = metaIntegrationPartitionStateRepository.findById(id)
            .orElseGet {
                MetaIntegrationPartitionStateEntity(
                    id = id,
                    initialStartOffset = initialStartOffset,
                    initialEndOffset = initialEndOffset
                )
            }

        state.committedOffset = committedOffset
        state.updatedAt = OffsetDateTime.now()

        metaIntegrationPartitionStateRepository.save(state)
    }

    /**
     * Обновляет подтверждённую позицию чтения партиции.
     * Возвращает true только при переходе через начальную границу или достижении её точно.
     */
    @Transactional
    fun updateCommittedOffset(
        consumerName: String,
        topic: String,
        partition: Int,
        committedOffset: Long
    ): Boolean {
        val id = MetaIntegrationPartitionStateId(
            consumerName = consumerName,
            topic = topic,
            partition = partition
        )

        val state = metaIntegrationPartitionStateRepository.findById(id)
            .orElseThrow {
                IllegalStateException(
                    "META partition state not found: consumerName=$consumerName, topic=$topic, partition=$partition"
                )
            }

        val previousOffset = state.committedOffset ?: state.initialStartOffset
        val reachedInitialEnd = previousOffset < state.initialEndOffset && committedOffset >= state.initialEndOffset

        state.committedOffset = committedOffset
        state.updatedAt = OffsetDateTime.now()
        metaIntegrationPartitionStateRepository.save(state)

        return reachedInitialEnd
    }

    /**
     * Проверяет все ожидаемые партиции AI, EDAS и НСИ.
     * Ключ карты — пара (consumer group, topic), значение — номера партиций из Kafka.
     */
    @Transactional(readOnly = true)
    fun isInitialLoadComplete(expected: Map<Pair<String, String>, Set<Int>>): Boolean {
        if (expected.size != EXPECTED_SOURCE_COUNT || expected.values.any { it.isEmpty() }) return false

        val ids = expected.flatMap { (source, partitions) ->
            val (consumerName, topic) = source
            partitions.map { partition ->
                MetaIntegrationPartitionStateId(consumerName = consumerName, topic = topic, partition = partition)
            }
        }

        val states = metaIntegrationPartitionStateRepository.findAllById(ids).associateBy { it.id }

        return ids.all { id ->
            val state = states[id] ?: return@all false
            // Пустая на старте партиция может не иметь подтверждённого offset.
            if (state.initialStartOffset == state.initialEndOffset) return@all true

            val committedOffset = state.committedOffset ?: return@all false
            committedOffset >= state.initialEndOffset
        }
    }

    private companion object {
        const val EXPECTED_SOURCE_COUNT = 3
    }
}


```
