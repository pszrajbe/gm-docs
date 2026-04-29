# InputGeometryFieldName Property

### Description

The **InputGeometryFieldName** property sets or gets the field name in
the input recordset containing the specific geometries which are to be
moved. This input field can be of any of the supported
[Subtypes](ms-its:GRHGDO.chm::/GD_Subtype_Property.htm) of *gdbSpatial*
(*gdbPoint*, *gdbLinear*, *gdbAreal*, *gdbAnySpatial*, *gdbCoverage*) or
*gdbGraphic* (includes all of preceding subtypes and *gdbGraphicsText*).

### Syntax

object.**InputGeometryFieldName**

### Elements

**object**

Required. The **MovePipe** object.

### DataType

Read-Write String

### Remarks

Specifying the **InputGeometryFieldName** property is required before
referencing the **OutputRecordset**. Otherwise, an error results.
