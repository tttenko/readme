```java

<changeSet id="remove-meta-k2-fields" author="KoptenkoMV">

    <comment>Удаление полей К2 из таблиц META и EDAS</comment>

    <dropColumn tableName="meta_ai_agent_state" columnName="block_owner"/>
    <dropColumn tableName="meta_ai_agent_state" columnName="execution_aef"/>

    <dropColumn tableName="meta_control_object_state" columnName="centralization_level"/>
    <dropColumn tableName="meta_control_object_state" columnName="block_owner"/>
    <dropColumn tableName="meta_control_object_state" columnName="block_owner_name"/>
    <dropColumn tableName="meta_control_object_state" columnName="technological_status"/>
    <dropColumn tableName="meta_control_object_state" columnName="outside_sbergile"/>

    <rollback>
        <addColumn tableName="meta_ai_agent_state">
            <column name="block_owner" type="VARCHAR(255)"/>
            <column name="execution_aef" type="BOOLEAN"/>
        </addColumn>

        <addColumn tableName="meta_control_object_state">
            <column name="centralization_level" type="TEXT"/>
            <column name="block_owner" type="TEXT"/>
            <column name="block_owner_name" type="TEXT"/>
            <column name="technological_status" type="TEXT"/>
            <column name="outside_sbergile" type="BOOLEAN"/>
        </addColumn>
    </rollback>

</changeSet>


Ссылка «Агент в МЕТА» формируется по AI.id и URL-template из backend config.
Ссылка на КА ФО формируется по AI.cafo_link_id



```
