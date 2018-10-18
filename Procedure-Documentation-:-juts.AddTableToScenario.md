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

Example Usage
```sql
EXEC juts.AddTableToScenario
    @scenarioId = @scenarioId
,   @tableSchema = 'dbo'
,   @tableName = 'myTable'
,   @initialValueCSV = ''
,   @expectedValueCSV = '''1'',''A''
''1'',''B''
''1'',''C'''
,   @resultsColumnOrderBy = 'keyId ASC, value ASC'
```