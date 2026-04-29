# InputGeometryFieldName Property

### Description

The **InputGeometryFieldName** property sets or gets the field name of
the input recordset which contains the geometry to filter. This input
field can be of any of the supported subtypes of *gdbSpatial* and
*gdbGraphic* (*gdbPoint*, *gdbLinear*, *gdbAreal*, *gdbAnySpatial*,
*gdbGraphicsText*) except *gdbCoverage*.

### Syntax

object.**InputGeometryFieldName**

### Elements

**object**

Required. The **SpatialFilterPipe** object.

### DataType

Read-Write String

### Remarks

Specifying the **InputGeometryFieldName** is required before referencing
the **OutputRecordset**. Otherwise, an error results.
