```java
Коллеги, привет! При деплое prm-ai-backend версии D-01.021.00-1105 падает пайплайн redeployImage.

Основной образ Backend успешно публикуется в Registry, но при docker push образа prm-ai-backend-liquibase возникает ошибка `unknown blob`, после чего pipeline завершается с exit code 1.

Можете, пожалуйста, проверить целевой Docker Registry и целостность слоёв образа?

```
