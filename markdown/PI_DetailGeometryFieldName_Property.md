# DetailGeometryFieldName Property

### Description

The **DetailGeometryFieldName** property sets or gets the name of the
detail geometry field used to determine which input features to
aggregate with detail features, based on spatial coincidence of geometry
values in the geometry fields.

### Syntax

object.**DetailGeometryFieldName**

### Elements

**object**

Required. The **AggregationPipe** object.

### DataType

Read-write VARIANT

### Remarks

This property may be null, or it may be a string representing a single
field name.

Only geometry fields of
[Type](ms-its:GRHGDO.chm::/GD_Type_Property00000095.htm) gdbSpatial and
[Subtype](ms-its:GRHGDO.chm::/GD_SubType_Property.htm) gdbPoint,
gdbLinear, gdbArea, gdbAnySpatial, and gdbGraphicsText are supported.
Spatial aggregation of graphics text is based on the text origin. Fields
of type gdbGraphic and/or subtype gdbCoverage are not supported.
