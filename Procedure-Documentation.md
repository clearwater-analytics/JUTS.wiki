# Procedures

## juts.CreateTestScenario
Creates a new scenario to be exercised when juts.RunScenarios is called.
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
         <td>@name</td>
         <td>VARCHAR(MAX)</td>
         <td>Yes</td>
         <td>The name of the test scenario you are creating</td>
         <td>'Simple Insert Statement'</td>
      </tr>
      <tr>
         <td>@comment</td>
         <td>VARCHAR(MAX)</td>
         <td>No</td>
         <td>An optional description of the test scenario to explain what it should do</td>
         <td>'Should insert a row into mySchema.MyTestTable'</td>
      </tr>
   </tbody>
</table>

## juts.AddCommandToScenario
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

## juts.AddTableToScenario
Adds a table to a scenario. The table can be given an initial value, an expected ending value, and information about how to evaluate the results.
<table>
	<tbody>
	   <tr>
		  <td class="highlight-grey confluenceTd" colspan="5" data-highlight-colour="grey"><em>Note: JUTS deals with foreign keys by dropping them, modifying data, and re-creating them. See notes section for more information.</em></td>
	   </tr>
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
		  <td>The test scenario ID for which this table and parameters apply.</td>
		  <td>1</td>
	   </tr>
	   <tr>
		  <td>@tableSchema</td>
		  <td>VARCHAR(MAX)</td>
		  <td>Yes</td>
		  <td>The schema of the table to be used.</td>
		  <td>'mySchema'</td>
	   </tr>
	   <tr>
		  <td>@tableName</td>
		  <td>VARCHAR(MAX)</td>
		  <td>Yes</td>
		  <td>The name of the table to be used.</td>
		  <td>'myTestTable'</td>
	   </tr>
	   <tr>
		  <td>@initialValueCSV</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>The row(s) the table should have at the start of the test. If this parameter is set, the table will be truncated and then re-populated with these values. <em>Please note that the original values in the table will be retored at the end of the tests.</em></td>
		  <td>
			 <p>'1,''Jason''</p>
			 <p>2,''Nichole'''</p>
		  </td>
	   </tr>
	   <tr>
		  <td>@expectedValueCSV</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>If set, the values in the table will be compared to the provided CSV to ensure they are the same.</td>
		  <td>
			 <p>'1,''Jason''</p>
			 <p>2,''Nichole'''</p>
		  </td>
	   </tr>
	   <tr>
		  <td>@resultsColumnOrderBy</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>An optional order by to be applied to the table before comparing to the given CSV. Used to ensure the results are deterministic.</td>
		  <td>'id ASC, name DESC'</td>
	   </tr>
	   <tr>
		  <td>@ignoreColumns</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>Specific columns can be ignored from the table values before comparing to the provided CSV (as defined by @resultsColumnOrderBy). This is useful when there are timestamps or other values that cannot be predicted.</td>
		  <td>'tsCreated,tsUpdated'</td>
	   </tr>
	   <tr>
		  <td>@ignoreConstraints</td>
		  <td>BIT</td>
		  <td>No</td>
		  <td>If set to 1, you can insert data while ignoring constraints such as foreign keys. In other words, when JUTS tries to add data or re-enable the constraints following the population of rows from @initialValueCSV, data will not be checked for violations.</td>
		  <td>1</td>
	   </tr>
	   <tr>
		  <td>@ignoreInsertColumns</td>
		  <td>VARCHAR(MAX)</td>
		  <td>No</td>
		  <td>A list of columns that have been left out of the @initialValueCSV.</td>
		  <td>
			 <p>'tsCreate,tsUpdated'</p>
		  </td>
	   </tr>
	</tbody>
 </table>
 
## juts.RunScenario
Executes the scenarios that have been added. At the end of this procedure, juts.ResetState is called automatically.</p>
<table>
	<tbody>
	   <tr>
		  <td>No parameters</td>
	   </tr>
	</tbody>
</table>
 
## juts.ResetState
For convenience while developing, this procedure will clear out the scenarios that have been added.
<table>
	<tbody>
	   <tr>
	   <tr>
		  <td>No parameters</td>
	   </tr>
	</tbody>
</table>
 

# Notes

## Setting Values on Tables with Foreign Keys
JUTS deals with foreign keys by dropping the constraints, modifying values, and then re-adding them.

If the data you provide in the @initialValuesCSV violates FK constraints and you do not set @ignoreConstraints = 1, you may get an error like the following:

> JUTS Could not re-create the following foreign key. Is the initial test data consistent with foreign key constraints?
> ALTER TABLE [dbo].[Two] ADD CONSTRAINT [FK_Two_to_One] FOREIGN KEY([A]) REFERENCES [dbo].[One] ([A])

To fix this, either correct your data or set @ignoreConstraints = 1.

## Binary Data Types

This applies to binary datatypes, such as UNIQUEIDENTIFIER.

Input:

The input data should be in hex format.

For example, the value of a UNIQUEIDENTIFIER in the @InitialValueCSV parameter of the juts.AddTableToScenario procedure might be 0x35434230363735362D334435382D3431

The CONVERT(VARBINARY, @value) can be used to get the hex value of a string/VARCHAR.

Output:

The output data should be in string format.

For example, the value of a UNIQUEIDENTIFIER in the @expectedValueCSV parameter of the juts.AddTableToScenario procedure might be '30424335-3736-3635-2D33-4435382D3431'