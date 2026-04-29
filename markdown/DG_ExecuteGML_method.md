# Execute Method

### Description

The **Execute** method exports attributes and geometry of the
**InputRecordsets** to the target specified in the
**OutputDataTarget/OutputSchemaTarget** property, in the order in which
the recordsets appear in the collection. Only *displayable* attributes
in the **InputRecordsets** are exported as elements (for example,
spatial key fields from Access are not exported). The primary key value
is always output in the \'fid\'/\'gml:id\' attribute, regardless of
whether the primary key is hidden or displayable.

The service can be interrupted using the **RecordProcessed** event. When
the export operation is interrupted, the service completes the export of
the current record being processed, and generates the output GML
data/schema before it stops execution.

### Syntax

object.**Execute**

### Elements

**object**

Required. The **ExportToGMLService** object.

### Return Value

***DataType***: Void\
***Description***:

### Remarks
