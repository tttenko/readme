```java

1. Добавляем константы в Metadata.ErrorMessages
const val CI_SOLUTIONS_EDIT_FORBIDDEN = "CI_SOLUTIONS_EDIT_FORBIDDEN"
const val AGENT_FIELDS_EDIT_FORBIDDEN = "AGENT_FIELDS_EDIT_FORBIDDEN"

В файл локализации добавляем:
CI_SOLUTIONS_EDIT_FORBIDDEN=Редактирование КЭ недоступно для данной инициативы
AGENT_FIELDS_EDIT_FORBIDDEN=Недостаточно прав для изменения переданных полей инициативы

2. Заменяем проверку архивности
if (hasCiSolutions && (agent.disabled == true || agent.archivedAt != null)) {
    throw AiForbiddenException(
        errorCode = CI_SOLUTIONS_EDIT_FORBIDDEN,
        message = messageProvider[CI_SOLUTIONS_EDIT_FORBIDDEN]
    )
}

3. Заменяем метод проверки прав
Заодно предлагаю использовать твой существующий userInfoProvider, как уже реализовано в других методах проекта.
/** Проверяет права пользователя на все переданные поля инициативы. */
private fun checkPatchPermissions(fields: Set<String>) {
    val roles = userInfoProvider.currentUser().roles

    val canEditCi = "TRANSFORMATION_OFFICE" in roles
    val canEditOther = "PROJECT_OFFICE" in roles || "CMS_ADMIN" in roles

    val allowed = fields.all { field ->
        if (field == "ciSolutions") canEditCi else canEditOther
    }

    if (!allowed || (!canEditCi && !canEditOther)) {
        throw AiForbiddenException(
            errorCode = AGENT_FIELDS_EDIT_FORBIDDEN,
            message = messageProvider[AGENT_FIELDS_EDIT_FORBIDDEN]
        )
    }
}



```
