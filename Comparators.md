## Fetch - comparing two queries in tool memory (between any two databases)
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
      ,[ModifiedDate]
 FROM [AdventureWorks2008R2].[Person].[Address]
 order by AddressID
         ]]>
        </sql>
        <sql datasourceName="PostgreSQL">
            <![CDATA[
select addressid, addressline1, addressline2, city, stateprovinceid, postalcode, modifieddate
from public.personaddress
order by addressid;
        ]]>
        </sql>
    </compare>
</cmpSqlResultsTest>
```
- datasourceName - names of connection to database engine defined in cmpSqlResults-config.xml file
- fetchSize - number of records fetched at once. Default is 100. Records are fetch in incremental way, thanks to this we can compere 
huge data sets "without out of memory problem" - please remember that comparing huge data set can be time consuming - consider using aggregating function
- chunk - number of differences after which further comparison is stopped. 0 (or if not set) means
never stop -> go to the end of all records. Number of differences visible in test result may
be smaller than real one if FETCH comparator stopped his job because of chunk. So if the number of
differences is equal to the chunk, it may mean that there are more differences. Default value is 0.
- diffTableSize - number of differences which will be displayed in logs. Even records from first DB/SQL and odd
from the second (so the table will have two times more rows than defined here). Default is 5.
- fileOutputOn - boolean value - if true all results will be saved in CSV files (same name as XML test
configuration file but with different prefix and extension). File may be incomplete
(if chunk > 0 - see above).
In case of FETCH comparator 3 files will be generated:
test_name_diff.csv   - CSV with differences (all or chunked)
test_name_sql1.csv   - all (or chunked) data returned by first SQL (from config below)
test_name_sql2.csv   - all (or chunked) data returned by second SQL (from config below)
Default is false.
- delta - when two compared values are floating-point, they will be considered as equal when difference
between them is less (or equal) than delta. You can set the same value as the BigDecimal/Java
can handle. Default is 0.

## Minus - comparing two queries by db engine (on one server) using MINUS/EXCEPT Sql operator
```xml
<cmpSqlResultsTest>
    <compare mode="MINUS" defaultDatasourceName="SQL_SERVER" diffTableSize="5">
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

## NMB_OF_RESULTS - asserting number of rows returned by query to predefined value
```xml
<cmpSqlResultsTest>
    <compare mode="NMB_OF_RESULTS">
        <sql datasourceName="PostgreSQL">
            <![CDATA[
SELECT addressid, addressline1, addressline2, city, stateprovinceid, postalcode, modifieddate
	FROM public.personaddress
    LIMIT 1
        ]]>
        </sql>
        <assert type="EQ">1</assert>
        <assert type="NE">0</assert>
        <assert type="LT">2</assert>
        <assert type="LE">1</assert>
        <assert type="GE">1</assert>
        <assert type="GT">0</assert>
    </compare>
</cmpSqlResultsTest>
```
- datasourceName - name of connection to database engine defined in cmpSqlResults-config.xml file
Supported assertions:
- EQ (equal),
- NE (not equak),
- LT (less than),
- LE (less or equal),
- GE (greater or equal),
- GT (greater than)
You can combine multiple assertions at the same time. If you do not specify any assertion, the test will pass


## FILE - comparing query to expected data in csv file
```xml
<cmpSqlResultsTest>
    <compare mode="FILE" diffTableSize="5" chunk="1000" fileOutputOn="true">
        <sql datasourceName="PostgreSQL" filename="sql1.sql" />
        <!-- separator -> CSV file separtor. Default is "," -->
        <file filename="fileSource.csv" separator=";" />
    </compare>
</cmpSqlResultsTest>
```
- diffTableSize - number of differences which will be displayed in logs. Even records from first DB/SQL and odd
from the second (so the table will have two times more rows than defined here). Default is 5.
- file filename - name of csv file with data to compare with query
- separator - CSV file separtor. Default is ","
- diffTableSize - number of differences which will be displayed in logs. Even records from first DB/SQL and odd
from the second (so the table will have two times more rows than defined here). Default is 5.
- chunk - number of differences after which further comparison is stopped. 0 (or if not set) means
never stop -> go to the end of all records. Number of differences visible in test result may
be smaller than real one if FETCH comparator stopped his job because of chunk. So if the number of
differences is equal to the chunk, it may mean that there are more differences. Default value is 0.
- fileOutputOn - boolean value - if true all results will be saved in CSV files (same name as XML test
configuration FILE but with different prefix and extension). File may be incomplete
(if chunk > 0 - see above).
In case of FILE comparator only 1 file will be generated:
test_name_minus.csv  - CSV with results returned by MINUS sql query
Default is false.

fileSource.csv:
```
"1";"1970 Napa Ct.";"NULL";"Bothell";"79";"98011";"2002-01-04 00:00:00.000"
"2";"9833 Mt. Dias Blv.";"NULL";"Bothell";"79";"98011";"2003-01-01 00:00:00.000"
"3";"7484 Roundtree Drive";"NULL";"Bothell";"79";"98011";"2007-04-08 00:00:00.000"
"4";"9539 Glenside Dr";"NULL";"Bothell";"79";"98011";"2003-03-07 00:00:00.000"
...
```

## OLAP - comparing mdx queries using Microsoft SQL Server jdbc drivers.
Datasource definition for connection to OLAP, please download additional dll [sqljdbc_auth.dll](https://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=11774) file 
and  put in windows/system32 folder to use WIN-AUTH (integratedSecurity=true).
```xml
<datasource maxPollSize="6">
    <name>SQL_SERVER_WIN_AUTH</name>
    <driver>com.microsoft.sqlserver.jdbc.SQLServerDriver</driver>
    <!-- to use WIN-AUTH (integratedSecurity=true) you must put sqljdbc_auth.dll file in windows/system32
    folder. Download it from here: https://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=11774 -->
    <url>jdbc:sqlserver://${SQL_SERVER};databaseName=master;integratedSecurity=true</url>
</datasource>
```
You can use fetch comparator to compare mdx queries, you can also compare mdx query with SQL using proper datasources.
```xml
<cmpSqlResultsTest>
    <compare mode="FETCH">
        <sql datasourceName="SQL_SERVER_WIN_AUTH">
            <![CDATA[
            SELECT *
            FROM OPENQUERY(CUBE, 'select {[Date].[CY 2005], [Date].[CY 2006] , [Date].[CY 2007]} on rows,
[Measures].[Internet Sales Amount] on columns from
[Adventure Works]');
            ]]>
        </sql>
        <sql datasourceName="SQL_SERVER_WIN_AUTH">
            <![CDATA[
            SELECT *
            FROM OPENQUERY(CUBE, 'select {[Date].[CY 2005], [Date].[CY 2006] , [Date].[CY 2007]} on rows,
[Measures].[Internet Sales Amount] on columns from
[Adventure Works]');
        ]]>
        </sql>
    </compare>
</cmpSqlResultsTest>
```