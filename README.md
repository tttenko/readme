```java

<changeSet id="rename-meta-ai-object-source-to-file-import" author="KoptenkoMV">

    <update tableName="initiative_meta_ai_object">
        <column name="source" value="FILE_IMPORT"/>
        <where>source = 'META'</where>
    </update>

    <rollback>
        <update tableName="initiative_meta_ai_object">
            <column name="source" value="META"/>
            <where>source = 'FILE_IMPORT'</where>
        </update>
    </rollback>

</changeSet>

```
