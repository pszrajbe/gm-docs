# Execute Method

### Description

The **Execute** method exports the geometry of the input recordset to
the target output file. No coordinate system transformation of the
geometry is performed during the export.

The service can be interrupted using the **RecordProcessed** event. When
the export operation is interrupted, the service completes the export of
the current record being processed, and generates the output file.

### Syntax

object.**Execute**

### Elements

**object**

Required. The **ExportToMstnV8Service** object.

### Remarks
