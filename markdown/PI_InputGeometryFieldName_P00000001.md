# InputGeometryFieldName Property

### Description

The **InputGeometryFieldName** property sets or gets the field name in
the input recordset that contains the specific geometries for which
center points are to be generated. This input field can be of any of the
supported [Subtypes](ms-its:GRHGDO.chm::/GD_Subtype_Property.htm) of
*gdbSpatial* (*gdbPoint*, *gdbLinear*, *gdbAreal*, *gdbAnySpatial*,
*gdbCoverage*) or *gdbGraphic* (all of preceding subtypes along with
*gdbGraphicsText*).

### Syntax

object.**InputGeometryFieldName**

### Elements

**object**

Required. The **CenterPointPipe** object.

### DataType

Read/Write String

### Remarks

Specifying the **InputGeometryFieldName** is required before referencing
the **OutputRecordset**. Otherwise, an error results.
