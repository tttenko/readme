```java
1. В Excel указано CROSSGOALD-12345.
2. MetaAiObjectsImportWorker вызывает jiraIssueRepository.findAgentIdsByCrossgoalKeys(), чтобы определить ID инициативы.
3. Репозиторий ищет запись в jira_issue, но только с project = 'crossgoal'.
4. Если у Delta-инициативы project = 'crossgoald', она не находится.
5. В результате импорт не привязывает данные к инициативе.
```
