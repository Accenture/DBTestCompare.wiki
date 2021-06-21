<img src="https://github.com/ObjectivityLtd/DBTestCompare/blob/master/images/DBTestCompare.png" alt="DBTestCompare" width="200">

**Application to compare results of two SQL queries** 

[![Build Status](https://dev.azure.com/DBTestCompare/Build/_apis/build/status/ObjectivityLtd.DBTestCompare)](https://dev.azure.com/DBTestCompare/Build/_build?definitionId=1&_a=summary)
[![Azure DevOps tests](https://img.shields.io/azure-devops/tests/DBTestCompare/Build/1?compact_message)](https://dev.azure.com/DBTestCompare/Build/_build?definitionId=1&_a=summary)

It reads tests definitions in XML format form [specified directory](https://github.com/ObjectivityLtd/DBTestCompare/tree/master/test-definitions) and than runs them (as TestNG test). 

If two SQL returns different results -> test fails. 

### How DBTestCompare works:

Comparing databases:

<img src="https://github.com/ObjectivityLtd/DBTestCompare/blob/master/images/comparingDB.png" alt="DBTestCompare">

With test data delivered by file:

<img src="https://github.com/ObjectivityLtd/DBTestCompare/blob/master/images/comparingDataDB.png" alt="DBTestCompare">

Application [supports TeamCity](https://github.com/ObjectivityLtd/DBTestCompare/wiki/Real-time-test-execution-progress-in-TeamCity) Service Messages ([##teamcity messages](https://confluence.jetbrains.com/display/TCD8/Build+Script+Interaction+with+TeamCity)) so if teamcityLogsEnabled is set to "true" (config file or command line parameter), you will see nice test tree in TeamCity logs.

To execute tests run program (Java 8 must be installed first (JDK or JRE)):

If you set JAVA_HOME variable:
```
java -jar DBTestCompare-1.0-SNAPSHOT-jar-with-dependencies.jar
```

or e.g.
```
"C:\Program Files\Java\jdk1.8.0_92\bin\java" -jar DBTestCompare-1.0-SNAPSHOT-jar-with-dependencies.jar
```

Program searches for tests definitions by default in folder ["test-definitions"](https://github.com/ObjectivityLtd/DBTestCompare/tree/master/test-definitions).
JDBC drivers must be present in ["jdbc_drivers"](https://github.com/ObjectivityLtd/DBTestCompare/tree/master/jdbc_drivers) folder.
Licensed database drivers are NOT included, only open source like MySQL, MariaDB and PostgreSQL. Download licensed database drivers from the producer of database e.g. Microsoft and put them in "jdbc_drivers" folder (on the same level as *.jar file). More details [here](https://github.com/ObjectivityLtd/DBTestCompare/wiki/Deploying-licensed-jdbc-drivers-(not-open-source))

You can override some of the application configuration properties, run app with:

 -DtestsDir=path             -set tests directory (default: test-definitions)
 
 -DteamcityLogsEnabled=true  -log test output in TeamCity format
 
 -DfilterInclude=a.b,g.z.f   -comma separated directories or test files which you want to include
 
 -DfilterExclude=a.b.test    -comma separated directories or test files which you want to exclude

for example:

```
java -DtestsDir=my_tests -jar DBTestCompare-1.0-SNAPSHOT-jar-with-dependencies.jar
```

### Provided features are listed in [README file.](https://github.com/ObjectivityLtd/DBTestCompare/blob/master/README.md)

#### Where to start?
-------------
- See [Getting started](https://github.com/ObjectivityLtd/DBTestCompare/wiki/Getting%20started).