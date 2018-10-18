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

Example usage
```sql
DECLARE @scenarioId INT

EXEC @scenarioId = juts.CreateTestScenario
    @name = 'Scenario Name'
,   @comment = 'Description of the scenario'
```