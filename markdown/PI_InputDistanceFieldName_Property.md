# InputDistanceFieldName Property

### Description

The **InputDistanceFieldName** property sets or gets the name of the
field within the input recordset that contains the distance for the
specific geometry to be buffered.

### Syntax

object.**InputDistanceFieldName**

### Elements

**object**

Required. The **BufferPipe** object.

### DataType

Read-Write String

### Remarks

This property is required before the **OutputRecordset** can be
referenced if the **DistanceType** property is set to be *gmbdVariable*.

The [Type](ms-its:GRHGDO.chm::/GD_Type_Property00000095.htm) of this
field must be *gdbText*, *gdbDouble*, *gdbSingle*, *gdbLong*,
*gdbInteger*, *gdbByte*, or *gdbCurrency*. If *gdbText*, the values
found in this field must be in the format described for the
**InputDistance** property. If numeric, the values found in this field
are interpreted as the "end distance value," with the "begin distance
value" assumed to be zero distance.

A null value in this field indicates that a bufferzone will not be
generated.
