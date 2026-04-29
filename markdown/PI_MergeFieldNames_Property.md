# MergeFieldNames Property

### Description

The **MergeFieldNames** property sets or gets the names of the fields
used to determine which features to merge, based on the equivalence of
the attribute values in tabular fields and/or the spatial coincidence
("touch" operator) of geometry values in geometry fields.

### Syntax

object.**MergeFieldNames**

### Elements

**object**

Required. The **MergePipe** object.

### DataType

Read-Write VARIANT

### Remarks

This property may be null, it may be a string representing a single
field name, or it may be a safe array of variants or strings containing
multiple field names.

A null value indicates that all input features are to be merged into a
single output feature. If one or more field names are provided, those
fields are used in determining which features to merge. For two features
to merge, each feature must have equal values in all identified tabular
fields, and geometries must touch in any identified geometry field.

Only tabular fields of
[Type](ms-its:GRHGDO.chm::/GD_Type_Property00000095.htm) *gdbText*,
*gdbByte*, *gdbInteger*, *gdbLong*, *gdbSingle*, *gdbDouble*,
*gdbCurrency*, *gdbBoolean*, *gdbMemo*, and *gdbDate* are supported.
Tabular fields of type *gdbLongBinary* and *gdbGUID* are not supported.

Only geometry fields of type *gdbSpatial* and subtype *gdbPoint*,
*gdbLinear*, *gdbArea*, and *gdbAnySpatial* are supported. Fields of
type *gdbGraphic* and/or subtype *gdbCoverage* and *gdbGraphicsText* are
not supported.
