```java

<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

    <changeSet id="backfill-ai-agent-archived-at" author="KoptenkoMV">

        <comment>Заполнить дату архивации отключённых инициатив из даты последнего изменения.</comment>

        <update tableName="ai_agent">
            <column name="archived_at" valueComputed="updated"/>
            <where>disabled = true AND archived_at IS NULL AND updated IS NOT NULL</where>
        </update>

        <!-- Для точного отката нужен сохранённый до миграции список изменённых записей. -->

    </changeSet>

</databaseChangeLog>



```
