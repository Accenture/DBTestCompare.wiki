## We can compare query to expected data defined in csv file and generate Excel test raport
```xml
<cmpSqlResultsTest>
    <compare mode="KEY" diffTableSize="5" chunk="0" fileOutputOn="true" keyColumns="2">
        <sql datasourceName="SQL_SERVER" filename="ContactTypeActualTable.sql"
             keyTableName="AdventureWorks2008R2.dbo.TemplateKeyComparatorContactType"
             keyTableColumns="Name varchar(50) NOT NULL" />
        <!-- separator -> CSV file separtor. Default is "," -->
        <file filename="ContactType.csv" separator=";" startAtRow="2" ignoredColumns="1,5" testSetColumn="1">
		     <transformers>
                <transformer column="1">REMOVE_LEADING_ZEROS</transformer>
             </transformers>
		</file>
    </compare>
</cmpSqlResultsTest>
```

Excel test report:
[[images/File.png]]
[[images/File_transformed.png]]
[[images/File_Aggregated.png]]
[[images/Db_sql.png]]
[[images/Db_results.png]]
[[images/Matches.png]]
[[images/Differences.png]]