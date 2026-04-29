# OutputSchemaMode

### Description

The **OutputSchemaMode** property sets or gets the mode that indicates
how the fields of the output recordset are determined.

### Syntax

object.**OutputSchemaMode**

### Elements

**object**

Required. The **UnionPipe** object.

### DataType

Read-Write OutputSchemaModeConstants

### Remarks

Possible values of this property are:

- *gmosmFirstRecordset* - 0
- *gmosmUnionAllRecordsets* - 1
- *gmosmIntersectAllRecordsets* - 2

If the property is set to the *gmosmFirstRecordset* constant, the output
fields are determined by the first input recordset of the
**InputRecordsets** collection.

If the property is set to the *gmosmUnionAllRecordsets* constant, the
output fields are determined by all input recordsets. The field is in
the output recordset if the field exists in at least one input
recordset.

If the property is set to the *gmosmIntersectAllRecordsets* constant,
the output fields are determined by all input recordsets. The field is
in the output recordset if the field exists in all input recordsets.

The matching fields are determined by name. If the type, subtype, size,
or coordinate system of the fields is in conflict, the exception is
raised.

Fields that exist in an input recordset and which are excluded from the
output recordset are ignored. Fields that exist on the output recordset
and do not exist on the input recordset return a NULL value for records
that correspond to this input recordset.
