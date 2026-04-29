# Execute Method

### Description

The **Execute** method exports attributes and geometry of the input
recordset to the target output file(s). Only *displayable* attributes in
the input recordset are exported (for example, spatial key fields are
not exported). No coordinate system transformation of the geometry is
performed during the export.

The service can be interrupted using the **RecordProcessed** event. When
the export operation is interrupted, the service completes the export of
the current record being processed and generates the output design file
before it stops execution.

### Syntax

object.**Execute( )**

### Elements

**object**

Required. The **ExportToDesignFileService** object.

### Return Value

***DataType***: Void\
***Description:***

### Remarks
