# Unique Property

### Description

The setting of the **Unique** property specifies whether the active
**GIndex** object is a unique (key) index for a table. If this property
is **True**, the **GIndex** object is a unique index.

### Syntax

object.**Unique**

### Elements

**object**

Required. The **GIndex** object.

### DataType

Read-write Boolean before the **GIndex** object is appended to a
**GIndexes** collection object; Read-only Boolean after it is appended.

### Remarks

A unique index is an index of table records ordered according to unique
values within the key fields; that is, there can be no duplicate values
in a single-field index or duplicate combinations of key field values in
a multiple-key index.

If both the **Unique** and [**Primary**](GD_Primary_Property.htm)
properties of a **GIndex** object are set to **True**, the index
uniquely identifies all records in the table in a predefined, logical
order. If the **Primary** property is set to **False**, the index is a
secondary index. Secondary indexes arrange records in a predefined order
without serving as an identifier for records in the table.
