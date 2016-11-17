You can store SQL queries [inline in xml](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/test-definitions/multilevel_tests/union_compare_failure_test.xml) test definition:
```xml
<cmpSqlResultsTest>
    <compare mode="FETCH" fetchSize="100" chunk="10" diffTableSize="5" fileOutputOn="false">
        <sql datasourceName="SQL_SERVER">
            <![CDATA[
SELECT [AddressID]
      ,[AddressLine1]
      ,[AddressLine2]
      ,[City]
      ,[StateProvinceID]
      ,[PostalCode]
      ,convert(varchar(30),[ModifiedDate],121)
 FROM [AdventureWorks2008R2].[Person].[Address]
 WHERE ModifiedDate BETWEEN '@datefrom@' AND '@dateto@'
 order by AddressID
         ]]>
        </sql>
        <sql datasourceName="PostgreSQL">
            <![CDATA[
SELECT addressid, addressline1, addressline2, city, stateprovinceid, postalcode, modifieddate
	FROM public.personaddress
   WHERE modifieddate BETWEEN '@datefrom@' AND '@dateto@'
   order by addressid;
        ]]>
        </sql>
    </compare>
</cmpSqlResultsTest>
```
or in [separated files](https://github.com/ObjectivityBSS/DBTestCompare/tree/master/test-definitions/sql-from-file) 
```xml
<cmpSqlResultsTest>
    <compare mode="MINUS" defaultDatasourceName="PostgreSQL" diffTableSize="10">
        <sql filename="sql1.sql" />
        <sql filename="sql2.sql" />
    </compare>
</cmpSqlResultsTest>
```
or use [mix of both](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/test-definitions/sql-from-file/mixed.xml):
```xml
<cmpSqlResultsTest>
    <compare mode="MINUS" defaultDatasourceName="PostgreSQL" diffTableSize="100">
        <sql filename="sql1.sql" />
        <sql>
            <![CDATA[
select addressid, addressline1, addressline2, city, stateprovinceid, postalcode, modifieddate
from public.personaddress
        ]]>
        </sql>
    </compare>
</cmpSqlResultsTest>
```