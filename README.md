```java
@Component
class MetaPayloadMapper(
    private val objectMapper: ObjectMapper
) {

    fun mapAiAgent(payload: ObjectNode): MetaAiAgentDto =
        objectMapper.treeToValue<MetaAiAgentDto>(payload)

    fun mapControlObject(payload: ObjectNode): EdasControlObjectDto =
        objectMapper.treeToValue<EdasControlObjectDto>(payload)

    fun mapNsiItem(payload: ObjectNode): MetaNsiItemDto =
        objectMapper.treeToValue<MetaNsiItemDto>(payload)
}
```
