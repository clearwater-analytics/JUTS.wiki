Adds SQL to be executed to a scenario. This is typically used for stored procedures or functions that are under test.
 <table>
	<tbody>
	   <tr>
		  <th>Parameter</th>
		  <th>Type</th>
		  <th>Required</th>
		  <th>Description</th>
		  <th>Example</th>
	   </tr>
	   <tr>
		  <td>@scenarioId</td>
		  <td>INT</td>
		  <td>Yes</td>
		  <td>The test scenario ID for which this command and parameters apply.</td>
		  <td>1</td>
	   </tr>
	   <tr>
		  <td>@command</td>
		  <td>NVARCHAR(MAX)</td>
		  <td>Yes</td>
		  <td>The stored procedure or function under test. This will execute after the tables are initialized and before the tables are compared.</td>
		  <td>'EXEC mySchema.InsertIntoTestTable @name = ''me'''</td>
	   </tr>
	   <tr>
		  <td>@initializationCode</td>
		  <td>NVARCHAR(MAX)</td>
		  <td>No</td>
		  <td>Defines code that should run in the same session as the command but before the command is executed. For example, this can be used to set up a table valued parameter that can be passed into the procedure or function being executed.</td>
		  <td>'DECLARE @name VARCHAR(100) = ''me'';'</td>
	   </tr>
	   <tr>
		  <td>@expectedReturnValue</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>If the function or stored procedure has a RETURN statement, it can be compared with this value to ensure the correct value was returned.</td>
		  <td>0</td>
	   </tr>
	   <tr>
		  <td>@expectedResultSetColumnsAndTypes</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>If the function or stored procedure returns a result set (as that of a SELECT statement), the column types can be defined here so that they can be captured and compared. <em>If @expectedResultSetCSV or @ignoreColumnsFromResultSet are defined, this parameter must also be defined.</em></td>
		  <td>'id INT, name VARCHAR(100)'</td>
	   </tr>
	   <tr>
		  <td>@expectedResultSetCSV</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>If the function or stored procedure returns a result set (as that of a SELECT statement), the expected result set can be compared to the CSV provided to ensure they match. All values will be in quotes (including numbers) except NULL values which will be shown as NULL. <em>If @expectedResultSetColumnsAndTypes or @ignoreColumnsFromResultSet are defined, this parameter must also be defined.</em></td>
		  <td>'''1'',''Jason'''</td>
	   </tr>
	   <tr>
		  <td>@ignoreColumnsFromResultSet</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>If the function or stored procedure returns a result set (as that of a SELECT statement), specific columns can be ignored from the comparison value (as defined in @expectedResultSetCSV). This is useful when there are timestamps or other values that cannot be predicted.</td>
		  <td>'tsCreated,tsUpdated'</td>
	   </tr>
	   <tr>
		  <td>@resultsColumnOrderBy</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>An optional order by to be applied to the result set before comparing to the given CSV. Used to ensure the results are deterministic.</td>
		  <td>'id ASC, name DESC'</td>
	   </tr>
	   <tr>
		  <td>@expectedException</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>If the command should throw an exception, this will compare the exception message with the expected value to ensure they are the same.</td>
		  <td>'Divide by zero error encountered.'</td>
	   </tr>
	</tbody>
</table>

Example Usage
```sql
EXEC juts.addCommandToScenario
    @scenarioId = @scenarioId
,   @command = 'EXEC dbo.myProc @p = 1'
,   @expectedResultSetColumnsAndTypes = 'keyId INT'
,   @expectedResultSetCSV = '''1'''
```