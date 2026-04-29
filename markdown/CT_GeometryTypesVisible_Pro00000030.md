# GeometryTypesVisible Property

### Description

The **GeometryTypesVisible** property specifies which geometry types are
shown by the control.

### Syntax

object.**GeometryTypesVisible**

### Elements

**object**

Required. The **GMTableStorage** object.

### DataType

Read-Write Long

### Remarks

By default, all feature classes and queries are shown without regard to
their primary geometry type. If this property is set to one or more
valid GField spatial geometry subtype constants, such as Point or
Coverage, then only feature classes whose primary geometry field is of
the corresponding data type(s) are shown.

Multiple geometry types can be specified by assigning a value that
consist of multiple types delimited by a plus sign (+).
