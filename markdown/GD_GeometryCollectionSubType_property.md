# GeometryCollectionSubType Property

### Description

The **GeometryCollectionSubType** property represents the geometry sub
type of the SQL parameter.

### Syntax

object.**GeometryCollectionSubType**

### Elements

**object**

Required. The **SQLParameter** interface.

### DataType

Read-Write Long

### Remarks

The property is optional. It is only used for spatial types representing
geometry collections when the extension creates new geometry objects in
the database. If it is not specified, the extension will use
gdbAnySpatial. This property becomes read-only after the first
**Execute** is called for the statement.
