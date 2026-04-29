# FieldList Property

### Description

The **FieldList** property gets or sets the field names that should be
removed from or added to the output recordset, depending on the value of
the FieldListMode property.

### Syntax

object.**FieldList**

### Elements

**object**

Required. The **SchemaProjectionPipe** object.

### DataType

Read-Write VARIANT

### Remarks

Default value for this property is NULL. The valid values for this
property are NULL, a string representing the name of an input field, an
array of strings, or an array of variants that contains a string. The
meaning of this property depends on the value of the FieldListMode
property, as follows:

- FieldListMode = gmsppExcludeFields

In this case the FieldList contains field names of fields that should be
removed from the output recordset. If this property contains a NULL
value, the output recordset will contain all fields from the input
recordset.

- FieldListMode = gmsppIncludeFields

In this case the FieldList contains field names of fields that should be
added to the output recordset. Since a recordset without any fields is
not allowed, the FieldList property cannot contain a NULL value if
FieldListMode is False.

The field names provided in this property are not validated against the
input recordset; that is, it is possible (by design) to provide the
names of fields which do not exist in the input recordset at the time
that the property is set.
