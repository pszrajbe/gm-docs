# FieldListMode Property

### Description

The **FieldListMode** property gets or sets the mode in which the
FieldList is to be interpreted.

### Syntax

object.**FieldListMode**

### Elements

**object**

Required. The **SchemaProjectionPipe** object.

### DataType

Read-Write gmsppFieldListModeConstants

### Remarks

This property has two possible enumerated values:

- gmsppExcludeFields - 1
- gmsppIncludeFields - 2

When set to gmsppExcludeFields, the FieldListMode designates that the
field names in the FieldList will be fields that are excluded from the
output recordset. When set to gmsppIncludeFields, the FieldListMode
designates that the field names in the FieldList will be the only ones
included in the output recordset.

Default value for this property is gmsppExcludeFields.
