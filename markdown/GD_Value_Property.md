# Value Property

### Description

The **Value** property sets or gets the value of a **GField** object
that is owned by a **GRecordsetG.GFields** collection object. The data
assigned to or returned by the **Value** property depends on the
**GField** object\'s type (Long, Binary, and so forth).

### Syntax

object.**Value**

### Elements

**object**

Required. The **GField** object.

### DataType

Read-write Variant

### Remarks

To assign a value to a **GField** object, the following three
requirements must be met:

1.  The **GField** object must belong to a **GFields** collection owned
    by a **GRecordset** object,
2.  The **GField.DataUpdatable** property must be **True**, and
3.  The value assigned must be the same (or coercable to) data type as
    specified by the **GField.Type** property.
