# ValueList Property

### Description

The **ValueList** property sets or gets the list of database values that
are used to filter the rows from the **InputRecordset**.

### Syntax

object.**ValueList**

### Elements

**object**

Required. The **ValueListFilterPipe** object.

### DataType

Read/Write Variant

### Remarks

This property is required before the **OutputRecordset** can be
referenced.

The value of the **FilterMode** property determines how the values in
the **ValueList** array are interpreted. If **FilterMode** is
*gmvlfpInclusion*, **ValueList** contains the list of values that will
appear in the output recordset. If **FilterMode** is *gmvlfpExclusion*,
**ValueList** contains the list of values that will not appear in the
output recordset.

**ValueList** can be either a two-dimensional or a one-dimensional
array. If only one field name is provided, **ValueList** is a
one-dimensional array that contains the database values on which to
filter. If it is a two-dimensional array, the first dimension
corresponds to the database values, and the second dimension corresponds
to the **FieldNames**.
