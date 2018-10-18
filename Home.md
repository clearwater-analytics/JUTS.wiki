# Contents

[Setting Up JUTS](https://github.com/clearwater-analytics/JUTS/wiki/Setting-up-JUTS)

[Creating JUTS Tests](https://github.com/clearwater-analytics/JUTS/wiki/Creating-JUTS-Tests)

[Procedure Documentation](https://github.com/clearwater-analytics/JUTS/wiki/Procedure-Documentation)

[Diagnosing Test Failures](https://github.com/clearwater-analytics/JUTS/wiki/Diagnosing-Test-Failures)

[Helpful Tips](https://github.com/clearwater-analytics/JUTS/wiki/Helpful-Tips)

# What is JUTS
JUTS is a simple SQL unit testing framework written in T-SQL.
JUTS can work as a stand-alone, user-run script or be set up to run with a deployment tool like liquibase.

# What can/can't it do?

JUTS can
* Create and run unit tests for Test-driven development
* Maintain and exercise unit tests to prevent breakages
* Run complex checks on the database schema
* Prevent database deploys when the checks fail

JUTS should not be used to
* Regression test
* Manipulate data

# Contents