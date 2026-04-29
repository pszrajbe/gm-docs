# OutputGeometrySubType Property

### Description

The **OutputGeometrySubType** property specifies the geometry subtype
(such as *gdbPoint, gdbLinear*, or *gdbAreal*) to be exported. This
property must be set when a feature class geometry field type is
*gdbAnySpatial*. Since the *.shp* file contains geometry of a single
shape type, this property should be set to one of the three primitive
geometry types (that is, *gdbPoint*, *gdbLinear*, or *gdbAreal*).

In the event that a given row in the input recordset does not contain
the specified geometry subtype, the service skips that record.

### Syntax

object.**OutputGeometrySubType**

### Elements

**object**

Required. The **ExportToShapeFileService** object.

### DataType

Read-Write long

### Remarks
