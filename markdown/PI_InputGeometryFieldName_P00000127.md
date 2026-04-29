# InputGeometryFieldName Property

### Description

The **InputGeometryFieldName** property sets or gets the name of the
field in the input recordset containing the geometry for which geometry
conflicts will be detected. This input field must be of
[Type](ms-its:GRHGDO.chm::/GD_Type_Property00000095.htm) *gdbSpatial*,
and the [Subtype](ms-its:GRHGDO.chm::/GD_Subtype_Property.htm) must be
*gdbPoint*, *gdbLinear*, *gdbAreal*, *gdbAnySpatial*, or *gdbCoverage*.

### Syntax

object.**InputGeometryFieldName**

### Elements

**object**

Required. The **ConflictDetectionPipe** object.

### DataType

Read-Write String

### Remarks

Specifying the InputGeometryFieldName is required before referencing the
OutputRecordset. Otherwise, an exception will be raised.
