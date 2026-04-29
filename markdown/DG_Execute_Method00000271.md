# Execute Method

### Description

The **Execute** method exports attributes and geometry of the input
recordset to the target output file. Only displayable attributes in the
input recordset are exported (for example, spatial key fields are not
exported).

The service object does not perform any coordinate transformation. The
service can be interrupted using the **RecordProcessed** event. When the
export operation is interrupted, the service completes the export of the
current record being processed and generates the output DWG or DXF file
before it stops execution.

### Syntax

object.**Execute()**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### Return Value

***DataType***: void\
