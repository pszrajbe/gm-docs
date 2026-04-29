# IgnoreNulls Property

### Description

The **IgnoreNulls** property determines whether null values are stored
in the index. If this property is **True**, fields with null values do
not have index entries. If this property is **False**, fields with a
null value have index entries.

### Syntax

object.**IgnoreNulls**

### Elements

**object**

Required. The **GIndex** object.

### DataType

Read-write Boolean before the **GIndex** object is appended to the
**GIndexes** collection.

Read-only Boolean after the **GIndex** object is appended to the
**GIndexes** collection.

### Remarks

If the [**Required**](GD_Required_Property.htm) property is **True**, an
entry with a null value is not added to an index regardless of the
**IgnoreNulls** property setting.
