```java

@param:Value("\${meta.links.cafo:}") private val cafoTemplate: String

2. В MetaAiObjectDescription оставить UUID и добавить ссылку:
@field:Schema(description = "Идентификатор КА ФО", nullable = true)
val cafoLinkId: UUID?,

@field:Schema(description = "Ссылка на КА ФО", nullable = true)
val cafoLink: String?

crossgoal = agent?.crossgoal,
metaLink = relation.metaLink,
cafoLinkId = agent?.cafoLinkId,
cafoLink = buildLink(cafoTemplate, agent?.cafoLinkId)

```
