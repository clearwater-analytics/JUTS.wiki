# Setup
In order to run JUTS, the setup scripts that create the framework will need to be run.
These scripts will create the "juts" database schema and populate it with the objects it needs.
As of now, the files that need to run are juts.sql and (optionally) juts.helpers.sql. The latter creates convenience methods that help generate test data.

# JUTS with Liquibase
JUTS can be set up to run with liquibase by using the included XML files, juts.setup.xml and juts.checkResults.xml.
Here is an example of how to include these files into your changeset file:
```xml
...

<!-- Not required but highly recommended -->
<!-- This will ensure tests only run on the development server -->
<changeSet id="unit-tests-setup" author="jmace" runAlways="true" context="unit-tests" failOnError="true">
    <preConditions>
        <sqlCheck expectedResult="YOUR_SERVER_NAME_HERE">SELECT @@servername</sqlCheck>
    </preConditions>
</changeSet>
 
<!-- include the framework -->
<include file="../juts/juts.setup.xml" />
 
<!-- Run the tests -->
<changeSet id="unit-tests" author="jmace" runAlways="true" context="unit-tests" failOnError="true">
    <sqlFile path="../tests/yourTestFile.sql"/>
</changeSet>
 
<!-- Check for failed tests and force liquibase to fail if there were any -->
<include file="../juts/juts.checkresults.xml" />

...
```