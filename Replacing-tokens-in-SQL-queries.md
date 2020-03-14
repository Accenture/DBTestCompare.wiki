We attached example of ANT [build.xml](https://github.com/ObjectivityLtd/DBTestCompare/blob/master/deploy/build.xml) script to demonstrate one of way how to replace tokens in SQL queries:

[Ant](https://www.mkyong.com/ant/how-to-install-apache-ant-on-windows/) and [Maven](https://maven.apache.org/install.html) must be installed first.

### Example of ant script for replacing tokens in SQL queries

Passing values of parameters datefrom and dateto by ANT: 

In main folder run command 
```
ant -buildfile ./deploy/build.xml tokens.copy.files,testdbq.run -Dconfig=DEV03 -Ddatefrom="2003-02-21 00:00:00.000" -Ddateto="2004-02-21 00:00:00.000"
```

Implementation of replacing tokens in [Sql queries](https://github.com/ObjectivityLtd/DBTestCompare/blob/master/test-definitions/fetch_compare_test/inline_sql_SQL_SERVER_PostgreSQL.xml) by values passed to ANT [build.xml](https://github.com/ObjectivityLtd/DBTestCompare/blob/master/deploy/build.xml) scripts:
```xml
<replace dir="${dist}\test-definitions\" includes="**\*.sql,**\*.xml" excludes="cmpSqlResults-config.xml" summary="true" failOnNoReplacements="true" >
	<replacefilter 
		token="@datefrom@" 
		value="${datefrom}"/>
	<replacefilter 
		token="@dateto@" 
		value="${dateto}"/>
</replace>
```
Use parameters @datefrom@ and @dateto@ in [SQL query](https://github.com/ObjectivityLtd/DBTestCompare/blob/master/test-definitions/fetch_compare_test/inline_sql_SQL_SERVER_PostgreSQL.xml):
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
