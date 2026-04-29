# Execute Method

### Description

The **Execute** method creates '*.mif*' and '*.mid*' files for creating
feature class or query tables (using import from MapInfo). Exports
attributes and geometry of the input recordset to the target output
files. Only displayable attributes in the input recordset are exported
(for example, spatial key fields are not exported).

The service can be interrupted using the **RecordProcessed** event. When
the export operation is interrupted, the service completes exporting the
current record being processed and generates all output files (.*mif*,
.*mid*) before it stops execution.

### Syntax

object.**Execute()**

### Elements

**object**

Required. The **ExportToMapInfoService** object.

### Remarks

The **Execute** method should be called only when the required
properties **InputRecordset** and **OutputFileName** are set.
