# Execute Method

### Description

The **Execute** method exports attributes and geometry of the input
recordset to the target output file(s). Only *displayable* attributes in
the input recordset are exported (for example, spatial key fields are
not exported).

The service can be interrupted using the **RecordProcessed** event.

When the export operation is interrupted, the service completes
exporting the current record being processed and generates all the
output files (*.dbf*, *.shx*, and .*shp*) before it stops execution.

### Syntax

object.**Execute( )**

### Elements

**object**

Required. The **ExportToShapeFileService** object.

### Return Value

***DataType***: void\
***Description:***

### Remarks
