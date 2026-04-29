# OutputGeometrySubType Property

[Example](https://sgisupport.intergraph.com/infocenter/index?page=content&id=CE2330)

### Description

The **OutputGeometrySubType** property specifies the geometry subtype
(such as *gdbPoint, gdbLinear*, or *gdbAreal*) to be exported. This
property must be set when a feature class geometry field type is
*gdbAnySpatial*. Since File Geodatabase contains geometry of a single
shape type, this property should be set to one of the three primitive
geometry types (that is, gdbPoint/gdbLinear/gdbAreal).

In the event that a given row in the input recordset does not contain
the specified geometry subtype then the service skips that record.

### Syntax

object.**OutputGeometrySubType**

### Elements

**object**

Required. The **ExportToFGDBService** object.

### DataType

Read-Write long

### Remarks
