### Microsoft SQL Server:
1. Download MS SQL Server JDBC driver from [download](https://www.microsoft.com/en-us/download/details.aspx?id=100855) site.
2. Paste **mssql-jdbc-8.2.0.jre8.jar** in "jdbc_drivers" folder. Files must have the same names as in [POM.xml file](https://github.com/ObjectivityLtd/DBTestCompare/blob/master/pom.xml#L41), if the downloaded version has a different name, rename it.
3. Paste auth\x86\sqljdbc_auth.dll in %programfiles(x86)%\Java\jre7\bin or windows\system32 folder to allow integrated windows authentication
(not necessary for SQL Server Connection, necessary for OLAP connection)

### Teradata
1. Download the Teradata JDBC driver from [download](https://downloads.teradata.com/download/connectivity/jdbc-driver) site 
2. Paste terajdbc-4.jar and  tdgssconfig-4.jar into "jdbc_drivers" folder. Files must have the same names as in [POM.xml file](https://github.com/ObjectivityLtd/DBTestCompare/blob/master/pom.xml#L41), if the downloaded version has a different name, rename it.