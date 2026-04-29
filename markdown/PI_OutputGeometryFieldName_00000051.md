# OutputGeometryFieldName Property

### Description

The **OutputGeometryFieldName** property sets or gets the field name in
the output recordset for the derived geometry. The derived geometry is
calculated by removing all portions of the geometry in the input
recordset that the geometries in the masking recordset overlays.

### Syntax

object.**OutputGeometryFieldName**

### Elements

**object**

Required. The **SpatialDifferencePipe** object.

### DataType

Read-Write String

### Remarks

An **OutputGeometryFieldName** is required before referencing the
**OutputRecordset** property. Otherwise, an error results.

The type of the added field will be *gdbSpatial* and the subtype of the
added field will be *gdbAnySpatial*. The coordinate system of the added
field is the same as the coordinate system of the input geometry field.
The added field contains a NULL geometry when a failure occurs.

**IMPORTANT**: The **OutputGeometryFieldName** and the
**InputGeometryFieldName** on the **SpatialDifferencePipe** cannot be
the same name.
