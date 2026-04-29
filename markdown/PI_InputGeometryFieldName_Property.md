# InputGeometryFieldName Property

### Description

The **InputGeometryFieldName** property sets or gets the field name in
the input recordset. This recordset contains the geometries to mask.

### Syntax

object.**InputGeometryFieldName**

### Elements

**object**

Required. The **SpatialDifferencePipe** object.

### DataType

Read-Write String

### Remarks

Specifying the **InputGeometryFieldName** is required before referencing
the **OutputRecordset** property. Otherwise, an error results.

**IMPORTANT**: The **OutputGeometryFieldName** and the
**InputGeometryFieldName** on the **SpatialDifferencePipe** cannot be
the same name.
