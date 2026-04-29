# CoordSystem Property

### Description

The **CoordSystem** property sets or gets the coordinate system
specification for the coordinate values in the input recordset. The same
coordinate system is used for the output oriented point geometries.

### Syntax

object.**CoordSystem**

### Elements

**object**

Required. The **CoordGeocodePipe** object.

### DataType

Read-Write **CoordSystem** Object

### Remarks

You must specify the **CoordSystem** property before referencing the
**OutputRecordset** property. Otherwise, an error results.
