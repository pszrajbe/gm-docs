# InputGeometryFieldName Property

### Description

The **InputGeometryFieldName** property sets or gets the field name in
the input recordset containing the specific geometries for which to
generate text point geometries. This input field type **must** be of
subtype *gdbPoint*, and may be of type *gdbSpatial* or *gdbGraphic*.

### Syntax

object.**InputGeometryFieldName**

### Elements

**object**

Required. The **GraphicsTextPipe** object.

### DataType

Read-Write String

### Remarks

Specifying the **InputGeometryFieldName** is required before referencing
the output recordset. Otherwise, an error results. If a null geometry
entry is encountered, it is passed through and no error is encountered.

Also, note that all types of point geometries are allowed as input, and
that a text point geometry will be placed at the origin of each point
geometry. For point collections, one text point geometry will be placed
at the origin of each point geometry in the collection.
