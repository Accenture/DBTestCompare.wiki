We attached example of ANT [build.xml](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/deploy/build.xml) script to demonstrate one of way how to compiling, replacing tokens in connection definition, replacing tokens in SQL queries:

[Ant](https://www.mkyong.com/ant/how-to-install-apache-ant-on-windows/) and [Maven](https://maven.apache.org/install.html) must be installed first.

In folder \deploy run command 
```
ant compile,tokens.copy.files,testdbq.run -Dconfig=DEV01
```
compile - compile maven project in \targer folder

tokens.copy.files - replacing tokens in connection definition and in SQL queries in \target folder

testdbq.run - execute tests in \targer folder

### Example of ant script for replacing tokens in connection definition 
Passing values of connection definition from config file by ANT 

In folder \deploy run command 
```
ant tokens.copy.files,testdbq.run -Dconfig=DEV01
```

File [cmpSqlResults-config.xml](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/test-definitions/cmpSqlResults-config.xml) with connection definitions should contain ${tokens} to be replaced by values 
from config file e.g. [DEV01](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/deploy/Config/DEV01)
```xml
<datasource maxPollSize="6">
    <name>MySQL</name>
    <driver>com.mysql.jdbc.Driver</driver>
    <url>jdbc:mysql://${MYSQLDBSERVER}:3306/${MYSQLDBNAME}</url>
    <user>${USERNAME}</user>
    <password>${PASSWORD}</password>
</datasource>
```

Implementation of config file [DEV01](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/deploy/Config/DEV01):
```
TERADATADBSERVER=TERADATADBSERVERVALUE
TERADATADBNAME=TERADATADBNAMEVALUE

SQL_SERVER=SQL_SERVERVALUE
SQL_SERVERINSTANCE=SQL_SERVERINSTANCEVALUE
SQL_SERVERDBNAME=SQL_SERVERDBNAMEVALUE

MYSQLDBSERVER=MYSQLDBSERVERVALUE
MYSQLDBNAME=MYSQLDBNAMEVALUE

POSTGRESSSQLDBSERVER=POSTGRESSSQLDBSERVERVALUE
POSTGRESSSQLDBNAME=POSTGRESSSQLDBNAMEVALUE

USERNAME=USERNAMEVALUE
PASSWORD=PASSWORDVALUE
```

Implementation of replacing tokens in ANT [build.xml](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/deploy/build.xml)  scripts:
```xml
	<macrodef name="copyfiles">
		<attribute name="todir" />
		<attribute name="fromdir" />
		<attribute name="includefiles" />
		<attribute name="flattenfolder" />
		<sequential>
			<copy todir="@{todir}" failonerror="false" verbose="true" flatten="@{flattenfolder}">
				<fileset dir="@{fromdir}" includes="@{includefiles}" />
				<filterchain>
					<filterreader classname="org.apache.tools.ant.filters.ReplaceTokens">
						<param type="propertiesfile" value=".\Config\${config}" />
						<param type="tokenchar" name="begintoken" value="${" />
						<param type="tokenchar" name="endtoken" value="}" />
					</filterreader>
				</filterchain>
			</copy>
		</sequential>
	</macrodef>
<copyfiles fromdir="${sourceFile}\test-definitions" todir="${dist}\test-definitions" includefiles="**/**" flattenfolder="false" />
```

### Example of ant script for replacing tokens in SQL queries

Passing values of parameters datefrom and dateto by ANT: 
In folder \deploy run command 
```
ant tokens.copy.files,testdbq.run -Dconfig=DEV03 -Ddatefrom="2003-02-21 00:00:00.000" -Ddateto="2004-02-21 00:00:00.000"
```

Implementation of replacing tokens in [Sql queries](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/test-definitions/fetch_compare_test/inline_sql_SQL_SERVER_PostgreSQL.xml) by values passed to ANT [build.xml](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/deploy/build.xml) scripts:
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
Use parameters @datefrom@ and @dateto@ in [SQL query](https://github.com/ObjectivityBSS/DBTestCompare/blob/master/test-definitions/fetch_compare_test/inline_sql_SQL_SERVER_PostgreSQL.xml):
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
