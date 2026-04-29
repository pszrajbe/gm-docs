# GeometryType Property

### Description

For a **FieldProperty** object, the **GeometryType** property gets the
type of geometry (linear, areal, and so forth) representing a feature
providing the **Type** property for the corresponding **GField** object
is *gdbspatial* or *gdbgraphic*.

The **GeometryType** property of a Field has the following possible
values:

**Meaning Value**

Line *gdbLinear* or 1

Area *gdbAreal* or 2

Compound *gdbAnySpatial* or 3

Coverage *gdbCoverage* or 4

Text *gdbGraphicsText* or 5

Point *gdbPoint* or 10

If the property is of any other type than these, the property request
returns an error.

For a **TableProperty** object, the **GeometryType** property returns
the type of geometry (linear, areal, and so forth) representing a
feature. The feature\'s primary geometry field specifies the geometry
type. A field is the primary geometry field when its corresponding
**FieldProperty** object\'s **PrimaryGeometryFlag** property is
**True**.

The **GeometryType** property of a Feature has the following possible
values:

**Meaning Value**

Line *gdbLinear* or 1

Area *gdbAreal* or 2

Compound *gdbAnySpatial* or 3

Coverage *gdbCoverage* or 4

Text *gdbGraphic* or 33

Point *gdbPoint* or 10

NonSpatial -1

The Feature should always support one of the above types.

### Syntax

object.**GeometryType**

### Elements

**object**

Required. The **FieldProperty** or **TableProperty** object.

### DataType

Read-only Long

### Remarks
