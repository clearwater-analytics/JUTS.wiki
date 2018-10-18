Gives a reasonable value of a specified type.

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
		<td>@datatype</td>
		<td>VARCHAR(MAX)</td>
		<td>Yes</td>
		<td>The SQL datatype for the generated value. For number types, the value is 1; for dates, the value is '20180101 12:12:12.123'; for strings, the value is 'A'.</td>
		<td>'varchar(max)'</td>
	 </tr>
	 <tr>
		<td>@offset</td>
		<td>INT</td>
		<td>No</td>
		<td>
		   <p>Specifies that the value should be changed by @offset amount. For example, an offset of 1 will give a 2 for an TINYINT datatype instead of a 1. For a char type, a 'B' will come back instead of an 'A'.</p>
		</td>
		<td>1</td>
	 </tr>
  </tbody>
</table>

Example Usage
```sql
EXEC juts.generateValueForType @datatype = 'INT', @offset = 1
```