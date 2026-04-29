# FieldNames Property

### Description

The **FieldNames** property sets or gets which subset of the
InputRecordset\'s fields will be used when filtering.

### Syntax

object.**FieldNames**

### Elements

**object**

Required. The **ValueListFilterPipe** object.

### DataType

Read/Write Variant

### Remarks

This property is required before the **OutputRecordset** can be
referenced.

This property may be a string that represents a single field name, or it
may be a safe array of variants or strings that contain multiple field
names. The elements in the array are the names of the fields to be used
when filtering.
