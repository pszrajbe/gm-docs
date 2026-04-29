# LRSGeometryFieldName Property

### Description

The **LRSGeometryFieldName** property gets or sets the geometry
definition field name of the LRS Recordset.

### Syntax

object.**LRSGeometryFieldName**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write String

### Remarks

The **LRSGeometryFieldName** property is required before the
**OutputRecordset** can be referenced. This field contains the linear
geometry; the type should be *gdbSpatial*, and subtype should be
*gdbLinear*.
