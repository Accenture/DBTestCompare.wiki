## We can compare two queries by db engine (on one server) using MINUS/EXCEPT Sql operator

Following query is executed in db engine:

_(Q1 EXCEPT Q2) Union (Q2 EXCEPT Q1)_

do not put semicolon at the end of query.

```xml
<cmpSqlResultsTest>
    <compare mode="MINUS" defaultDatasourceName="SQL_SERVER" diffTableSize="5" fileOutputOn="false">
        <sql>
         <![CDATA[
SELECT [AddressID]
      ,[AddressLine1]
      ,[AddressLine2]
      ,[City]
      ,[StateProvinceID]
      ,[PostalCode]
      ,[ModifiedDate]
  FROM [AdventureWorks2008R2].[Person].[Address]
        ]]>
        </sql>
        <sql>
        <![CDATA[
SELECT [AddressID]
      ,[AddressLine1]
      ,[AddressLine2]
      ,[City]
      ,[StateProvinceID]
      ,[PostalCode]
      ,[ModifiedDate]
  FROM [AdventureWorks2008R2].[Person].[Address]
        ]]>
        </sql>
    </compare>
</cmpSqlResultsTest>
```

- defaultDatasourceName - name of connection to database engine defined in cmpSqlResults-config.xml file
- diffTableSize - number of differences which will be displayed in logs. Even records from first DB/SQL and odd
from the second (so the table will have two times more rows than defined here). Default is 5.
- fileOutputOn - boolean value - if true all results will be saved in CSV files (same name as XML test
configuration file but with different prefix and extension). File may be incomplete
(if chunk > 0 - see above).
In case of MINUS comparator only 1 file will be generated:
test_name_minus.csv  - CSV with results returned by MINUS sql query
Default is false.