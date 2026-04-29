# OutputStatusFieldName Property

### Description

The **OutputStatusFieldName** property specifies the name of the output
recordset field containing a status description. The field value is
empty unless an error has occurred in determining the difference between
an input recordset geometry and the mask recordset geometry.

### Syntax

object.**OutputStatusFieldName**

### Elements

**object**

Required. The **SpatialDifferencePipe** object.

### DataType

Read-Write String

### Remarks

An **OutputStatusFieldName** is required before referencing the
**OutputRecordset** property. Otherwise, an error results. The type of
the added field will be *gdbText*. The added field will be empty by
default. However, it is filled if a failure in calculating the output
geometry occurs.
