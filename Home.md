# Wiki Contents

[Setting Up JUTS](https://github.com/clearwater-analytics/JUTS/wiki/Setting-up-JUTS)

[Creating JUTS Tests](https://github.com/clearwater-analytics/JUTS/wiki/Creating-JUTS-Tests)

[Procedure Documentation](https://github.com/clearwater-analytics/JUTS/wiki/Procedure-Documentation)

[Diagnosing Test Failures](https://github.com/clearwater-analytics/JUTS/wiki/Diagnosing-Test-Failures)

[Helpful Tips](https://github.com/clearwater-analytics/JUTS/wiki/Helpful-Tips)

# About JUTS

## What is JUTS
JUTS is a simple SQL unit testing framework written in T-SQL.
JUTS can work as a stand-alone, user-run script or be set up to run with a deployment tool like [Liquibase](https://www.liquibase.org/).

## What can/can't it do?

JUTS can
* Create and run unit tests for Test-driven development
* Maintain and exercise unit tests to prevent breakages
* Run complex checks on the database schema
* Prevent database deploys when the checks fail

JUTS should not be used to
* Regression test
* Manipulate data

## How does it work?

The setup scripts will create a "juts" schema with all of the required objects in it. Tests are run in transactions that are rolled back upon test completion, even if an error occurs during the test.

The steps looks like this:
* While there are tests
  * A transaction is started
  * If any tables were added to the scenario with an initial state, the table is truncated and populated with the specified values
  * The commands are executed and the outputs are compared
  * If any tables were added to the scenario with an expected state, the states are checked
  * The transaction is rolled back
  * Failures are written to the juts.failures table