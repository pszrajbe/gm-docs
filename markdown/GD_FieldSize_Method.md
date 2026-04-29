# FieldSize Method

### Description

The **FieldSize** method returns the number of bytes in a memo or OLE
Object (Long Binary) type **GField** object in a
**GRecordset**.**GFields** collection.

### Syntax

object.**FieldSize**

### Elements

**object**

Required. The **GField** object.

### Return Value

***DataType:*** Long\
***Description:*** Number of bytes.

### Remarks

The **FieldSize** method cannot be used for a **GField** object with a
type of *gdbSpatial* or *gdbGraphic*. Instead, use the **Size** property
to return the size.

Because the size of an OLE Object or Memo field can exceed 64K, assign
the value returned by **FieldSize** property to a variable large enough
to store a Long variable.
