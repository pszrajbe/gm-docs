# LRSGeometryFieldName Property

### Description

The **LRSGeometryFieldName** gets or sets the name of a field in the LRS
Recordset that contains geometry of the LRS features.

### Syntax

object.**LRSGeometryFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The **LRSGeometryFieldName** property is required before the
**OutputRecordset** can be referenced. This field contains the linear
geometry; the type should be *gdbSpatial* and the subtype should be
*gdbLinear*.
