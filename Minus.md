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
- minusQueryIndicatorOn - Minus Query Indicator for easiest analysis results of Minus\Except query, if set to "true" 'query1' and 'query2' columns are added 
```sql
(         
SELECT [AddressID]
      ,...
      ,[ModifiedDate]
      ,'query1' 
 FROM [AdventureWorks2008R2].[Person].[Address]
  where AddressID <> 1
        
         EXCEPT 
        
SELECT [AddressID]
      ,...
      ,[ModifiedDate]
      ,'query1' 
 FROM [AdventureWorks2008R2].[Person].[Address]
    where AddressID <> 2
        
        ) UNION (
        
SELECT [AddressID]
      ,...
      ,[ModifiedDate]
      ,'query2' 
 FROM [AdventureWorks2008R2].[Person].[Address]
    where AddressID <> 2
        
         EXCEPT 
         
SELECT [AddressID]
      ,...
      ,'query2' 
 FROM [AdventureWorks2008R2].[Person].[Address]
  where AddressID <> 1      
        )
```
Additional columns helps to indicate from which query differences were returned 
```
[minus_many_xml_files.PersonAddress_SQL_SERVER_first] Differences in SQL queries found -  expected [0] but found [2]
[minus_many_xml_files.PersonAddress_SQL_SERVER_first] The table of differences (2 rows):
 _________________________________________________________________________________________________________________ 
|AddressID|AddressLine1        |AddressLine2|City     |StateProvinceID|PostalCode|ModifiedDate           |        |
|_________|____________________|____________|_________|_______________|__________|_______________________|________|
|'2'      |'9833 Mt. Dias Blv.'|'<NULL>'    |'Bothell'|'79'           |'98011'   |'2003-01-01 00:00:00.0'|'query1'|
|'1'      |'1970 Napa Ct.'     |'<NULL>'    |'Bothell'|'79'           |'98011'   |'2002-01-04 00:00:00.0'|'query2'|
|_________|____________________|____________|_________|_______________|__________|_______________________|________
```

In case of MINUS comparator only 1 file will be generated:
test_name_minus.csv  - CSV with results returned by MINUS sql query
Default is false.