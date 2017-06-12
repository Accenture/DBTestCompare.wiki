### Microsoft SQL Server:
1. Download MS SQL Server JDBC driver from [download](https://www.microsoft.com/en-us/download/details.aspx?id=11774) site.
2. Paste **sqljdbc4.jar** in "jdbc_drivers" folder (name of driver file must be _sqljdbc4.jar_; if downloaded version has different name, rename it to _sqljdbc4.jar_).
3. Paste auth\x86\sqljdbc_auth.dll in %programfiles(x86)%\Java\jre7\bin or windows\system32 folder to allow integrated windows authentication
(not necessary for SQL Server Connection, necessary for OLAP connection)

### Teradata
1. Download the Teradata JDBC driver from [download](https://downloads.teradata.com/download/connectivity/jdbc-driver) site 
2. Paste terajdbc4.jar and tdgssconfig.jar into "jdbc_drivers" folder.