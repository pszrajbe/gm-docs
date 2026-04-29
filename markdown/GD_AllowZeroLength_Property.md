# AllowZeroLength Property

### Description

The **AllowZeroLength** property indicates whether a zero-length string
(\"\") is a valid setting for the [**Value**](GD_Value_Property.htm)
property of a **GField** object with a *gdbText* or *gdbMemo* data type.

### Syntax

object.**AllowZeroLength**

### Elements

**object**

Required. The **GField** object.

### DataType

The read/write characteristics depend on the object owning the
**GField** object as follows:

**GIndex** Not Supported\
**GRecordset** Read-only Boolean\
**GTableDef** Read-write Boolean before the **GField** object is
appended to the **GTableDef.GFields** collection; Read-only Boolean
after the **GField** object is appended

### Remarks

Referencing the **AllowZeroLength** property for a **GField** owned by a
**GIndex.GFields** collection results in an error.
