Turns a table into a CSV string that is usable by JUTS.

<table>
  <colgroup>
	 <col/>
	 <col/>
	 <col/>
	 <col/>
	 <col/>
  </colgroup>
  <tbody>
	 <tr>
		<th colspan="5">
		   <h3 id="JUTSHelpers-juts.tableToCSV.1"><strong>juts.tableToCSV</strong></h3>
		</th>
	 </tr>
	 <tr>
		<th>Parameter</th>
		<th>Type</th>
		<th>Required</th>
		<th>Description</th>
		<th>Example</th>
	 </tr>
	 <tr>
		<td>@database</td>
		<td>VARCHAR(MAX)</td>
		<td>No</td>
		<td>The database of the table that will be turned into a CSV, Defaults to the current database.</td>
		<td>'tempdb'</td>
	 </tr>
	 <tr>
		<td>@schema</td>
		<td><span>VARCHAR(MAX)</span></td>
		<td>No</td>
		<td>
		   <p>The schema of the table that will be turned into a CSV. Defaults to the default database schema.</p>
		</td>
		<td>'dbo'</td>
	 </tr>
	 <tr>
		<td>@table</td>
		<td><span>VARCHAR(MAX)</span></td>
		<td>Yes</td>
		<td>The name of the table that will be turned into a CSV.</td>
		<td>'#temp'</td>
	 </tr>
	 <tr>
		<td>@data</td>
		<td>VARCHAR(MAX)</td>
		<td>Yes</td>
		<td>The variable the will be used to hold the output string.</td>
		<td>@csv OUTPUT</td>
	 </tr>
  </tbody>
</table>

Example Usage
```
DECLARE @csv VARCHAR(MAX)
EXEC juts.tableToCSV @database = 'tempdb', @schema = '', @table = '#temp', @data = @csv OUTPUT
SELECT @csv
```