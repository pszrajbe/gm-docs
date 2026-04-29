# InputJoinFieldNames Property

### Description

The **InputJoinFieldNames** property sets or gets the names of the
fields used to determine which input features to aggregate with detail
features, based on the equivalence of the attribute values in tabular
fields.

### Syntax

object.**InputJoinFieldNames**

### Elements

**object**

Required. The **AggregationPipe** object.

### DataType

Read-Write VARIANT

### Remarks

This property may be null, it may be a string representing a single
field name, or it may be a safe array of variants or strings containing
multiple field names. If an array, the fields must be ordered to match
the order of the corresponding fields identified through the
**DetailJoinFieldNames** property.

For two features to aggregate, each feature must have equal values in
all identified tabular fields, and geometries must interact in the
identified geometry fields (specified through **InputGeometryFieldName**
and **DetailGeometryFieldName**).

Only tabular fields of
[Type](ms-its:GRHGDO.chm::/GD_Type_Property00000095.htm) gdbText,
gdbByte, gdbInteger, gdbLong, gdbSingle, gdbDouble, gdbCurrency,
gdbBoolean, gdbDate, and gdbGUID are supported. Tabular fields of type
gdbMemo and gdbLongBinary are not supported, and fields of type
gdbSpatial and gdbGraphic are also not supported. For two fields to be
compared they must match in general data type, either as text (gdbText),
numeric (gdbByte, gdbInteger, gdbLong, gdbSingle, gdbDouble,
gdbCurrency), date (gdbDate), or boolean (gdbBoolean).
