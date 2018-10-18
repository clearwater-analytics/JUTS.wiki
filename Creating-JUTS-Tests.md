# General Form of JUTS Tests

The below pseudo-code illustrates how tests are setup in JUTS:

```
Create the first test scenario
Add commands to the first test scenario
Add tables to the first test scenario
 
Create the second test scenario
Add commands to the second test scenario
Add tables to the second test scenario
 
Create the third test scenario
Add commands to the third test scenario
Add tables to the third test scenario
 
...
 
Run all scenarios
```

The procedures used to to this are listed on the procedures page.

# Working Example
Below is a working example of a JUTS unit test.

## Setup
This will set up the objects we want to test.
```sql
-------------------------------------------------
-- Here are the tables we will be working with
-------------------------------------------------
 
IF (OBJECT_ID('dbo.myKeyTable') IS NULL)
BEGIN
    CREATE TABLE dbo.myKeyTable
    (   keyId   INT         IDENTITY(1,1)   PRIMARY KEY
    ,   keyName VARCHAR(10)
    ,   addedOn DATETIME
    )
END
 
IF (OBJECT_ID('dbo.myValueTable') IS NULL)
BEGIN
    CREATE TABLE dbo.myValueTable
    (   keyId   INT
    ,   value   VARCHAR(100)
    ,   FOREIGN KEY (keyId) REFERENCES dbo.myKeyTable(keyId)
    )
END
 
 
 
-------------------------------------------------
-- Here are the procedure we will be working with
-------------------------------------------------
 
IF (OBJECT_ID('dbo.TestInsertStuff') IS NULL)
BEGIN
    EXEC('CREATE PROCEDURE dbo.TestInsertStuff AS RETURN');--
END
;--
GO
ALTER PROCEDURE dbo.TestInsertStuff
(   @key    VARCHAR(10)
,   @values VARCHAR(MAX)
)
AS
    IF NOT EXISTS (SELECT 1 FROM dbo.myKeyTable WHERE keyName = @key)
        INSERT INTO dbo.myKeyTable (keyName, addedOn) VALUES (@key, GETDATE())
  
    INSERT INTO
        dbo.myValueTable
        (   keyId
        ,   value
        )
    OUTPUT
        INSERTED.*
    SELECT
            k.keyId
        ,   t.Token as value
    FROM
        myKeyTable k
        CROSS APPLY dbo.split(@values, ',') t
        LEFT JOIN myValueTable v
            ON  k.keyId = v.keyId
            AND v.value = t.Token
    WHERE
            keyName = @key
        AND v.value IS NULL
GO

-- Example usage:
-- EXEC dbo.testInsertStuff @key = 'A', @values = '1, 2, 3'
-- SELECT * FROM dbo.myKeyTable
-- SELECT * FROM dbo.myValueTable
```

## Example
This will test the above objects to ensure they work as intended.
```sql
-------------------------------------------------
-- JUTS TESTS
-------------------------------------------------
 
-- for convenience in storing the current scenarioId
DECLARE @scenarioId INT
  
-- We create our first test
EXEC @scenarioId = juts.CreateTestScenario
    @name = 'Simple Insert'
,   @comment = 'Ensure we can insert into an empty table'
 
-- Then we add a procedure call to our test
-- This is the "code under test"
EXEC juts.addCommandToScenario
    @scenarioId = @scenarioId
,   @command = 'EXEC dbo.TestInsertStuff @key = ''T'', @values = ''A,B,C''' -- this is the actual command we want to test
,   @expectedReturnValue = NULL                                             -- we don't expect a scalar to be returned
,   @expectedResultSetColumnsAndTypes = 'keyId INT, value VARCHAR(100)'     -- This is the definition of the result set we expect to get back
,   @expectedResultSetCSV = '''1'',''A''
''1'',''B''
''1'',''C'''                                                                -- These are the values of the result set we expect
 
-- Add the values table to our scenario
-- The order we add tables in is important, since we are truncating tables with FK's
EXEC juts.AddTableToScenario
    @scenarioId = @scenarioId
,   @tableSchema = 'dbo'
,   @tableName = 'myValueTable'
,   @initialValueCSV = ''                                                   -- We want the table to start out empty
,   @expectedValueCSV = '''1'',''A''
''1'',''B''
''1'',''C'''                                                                -- we expect to the table to look like this after the procedure is called
,   @resultsColumnOrderBy = 'keyId ASC, value ASC'                          -- Ensure the order is deterministic
 
-- Add the keys table
EXEC juts.AddTableToScenario
    @scenarioId = @scenarioId
,   @tableSchema = 'dbo'
,   @tableName = 'myKeyTable'
,   @initialValueCSV = ''                                                   -- Again, we want the table to start out empty
,   @expectedValueCSV = '''1'',''T'''                                       -- We expect only this row in the table after the procedure is called
,   @ignoreColumns = 'addedOn'                                              -- We don't want to look at the date column, because we can't control the system time
 
 
-- We could add additional tests here
 
-- Run our test!
EXEC juts.RunScenarios
```