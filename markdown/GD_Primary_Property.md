# Primary Property

### Description

The setting of the **Primary** property determines if the current
**GIndex** object is a primary index for the table. A primary index has
one or more fields that uniquely identify all records in a table in a
specified order.

### Syntax

object.**Primary**

### Elements

**object**

Required. The **GIndex** object.

### DataType

Read-write Boolean for the following conditions:

- The **GIndex** object is a new **GIndex** object.
- The **GIndex** object is appended to a **GTableDef** that is not
  appended to the **GTableDefs** collection.

Read-only Boolean for an existing **GIndex** object that does not meet
the read-write conditions.

### Remarks

Because the primary index field must be unique, the
[**Unique**](GD_Unique_Property.htm) property of the **GIndex** object
must be **True**. If the primary **GIndex** consists of more than one
field, each field can contain duplicate values, but the combination of
values from all the indexed fields must be unique.
