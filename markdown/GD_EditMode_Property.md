# EditMode Property

### Description

The **EditMode** property indicates the state of editing for the current
record. Editing states are that the current record is in the copy
buffer, a new record is in the copy buffer, or no record is in the copy
buffer.

Select the **Constant** button for a list of possible values.

### Syntax

object.**EditMode**

### Elements

**object**

Required. The **GRecordset** object.

### DataType

Read-only integer.

### Remarks

The [**CancelUpdate**](GD_CancelUpdate_Method.htm) or
[**Update**](GD_Update_Method.htm) methods set the **EditMode** property
to 0. Also, any method (such as one of the
[move](javascript:Related1.Click()) methods) or property (such as
setting the [**Bookmark**](GD_Bookmark_Property.htm) property) that
repositions the record pointer automatically cancels the update and sets
the **EditMode** property to 0.
