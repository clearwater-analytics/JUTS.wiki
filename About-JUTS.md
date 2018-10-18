# What is JUTS
JUTS is a simple SQL unit testing framework written in T-SQL.
JUTS can work as a stand-alone, user-run script or be set up to run with a deployment tool like [Liquibase](https://www.liquibase.org/).

# What can/can't it do?

JUTS can
* Create and run unit tests for Test-driven development
* Maintain and exercise unit tests to prevent breakages
* Run complex checks on the database schema
* Prevent database deploys when the checks fail

JUTS should not be used to
* Regression test
* Manipulate data
* Verify multi-resultset procedures (unless only the last result set is required; see "Limitations")

# Limitations

JUTS currently can only check one result set per stored procedure. If you have a stored procedure that leverages multi-resultsets, only the last result set will be checked.

For example, consider the below code:

```sql
CREATE PROCEDURE dbo.Test
AS
    -- First result set
    SELECT 1 as A
    -- Second result set
    SELECT 2 as B, 3 as C
GO
```

In this example, JUTS can only verify the results of the second query ("'2','3'", in this case).

# How does it work?

The setup scripts will create a "juts" schema with all of the required objects in it. Tests are run in transactions that are rolled back upon test completion, even if an error occurs during the test.

The steps looks like this:
* While there are tests
  * A transaction is started
  * If any tables were added to the scenario with an initial state, the table is truncated and populated with the specified values
  * The commands are executed and the outputs are compared
  * If any tables were added to the scenario with an expected state, the states are checked
  * The transaction is rolled back
  * Failures are written to the juts.failures table