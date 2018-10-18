# Procedures

## Core Procedures

[juts.CreateTestScenario](https://github.com/clearwater-analytics/JUTS/wiki/Procedure-Documentation-:-juts.CreateTestScenario)

[juts.AddCommandToScenario](https://github.com/clearwater-analytics/JUTS/wiki/Procedure-Documentation-:-juts.AddCommandToScenario)

[juts.AddTableToScenario](https://github.com/clearwater-analytics/JUTS/wiki/Procedure-Documentation-:-juts.AddTableToScenario)

[juts.RunScenario](https://github.com/clearwater-analytics/JUTS/wiki/Procedure-Documentation-:-juts.RunScenario)

[juts.ResetState](https://github.com/clearwater-analytics/JUTS/wiki/Procedure-Documentation-:-juts.ResetState)

## Helpers

[juts.generateValueForType](https://github.com/clearwater-analytics/JUTS/wiki/Procedure-Documentation-:-juts.generateValueForType)

[juts.tableToCSV](https://github.com/clearwater-analytics/JUTS/wiki/Procedure-Documentation-:-juts.tableToCSV)

## Notes

### Setting Values on Tables with Foreign Keys
JUTS deals with foreign keys by dropping the constraints, modifying values, and then re-adding them.

If the data you provide in the @initialValuesCSV violates FK constraints and you do not set @ignoreConstraints = 1, you may get an error like the following:

> JUTS Could not re-create the following foreign key. Is the initial test data consistent with foreign key constraints?
> ALTER TABLE [dbo].[Two] ADD CONSTRAINT [FK_Two_to_One] FOREIGN KEY([A]) REFERENCES [dbo].[One] ([A])

To fix this, either correct your data or set @ignoreConstraints = 1.

### Binary Data Types

This applies to binary datatypes, such as UNIQUEIDENTIFIER.

Input:

The input data should be in hex format.

For example, the value of a UNIQUEIDENTIFIER in the @InitialValueCSV parameter of the juts.AddTableToScenario procedure might be 0x35434230363735362D334435382D3431

The CONVERT(VARBINARY, @value) can be used to get the hex value of a string/VARCHAR.

Output:

The output data should be in string format.

For example, the value of a UNIQUEIDENTIFIER in the @expectedValueCSV parameter of the juts.AddTableToScenario procedure might be '30424335-3736-3635-2D33-4435382D3431'