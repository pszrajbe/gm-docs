# GetChunk Method

### Description

The **GetChunk** method returns all or a portion of the contents of a
memo or OLE Object (Long Binary) in the **GFields** collections of a
**GRecordset** object.

### Syntax

object.**GetChunk(*Offset,*** ***Bytes*)**

### Elements

**object**

Required. The **GField** object

**Offset**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** A numeric expression specifying the number of bytes
to omit before copying.

**Bytes**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** A numeric expression specifying the number of bytes
to return.

### Return Value

***DataType:*** Variant\
***Description:*** A portion of the **GField** object.

### Remarks

The **GetChunk** method cannot be used for a **GField** object with a
type of *gdbSpatial* or *gdbGraphic*. Instead, use the
[**Value**](GD_Value_Property.htm) property.

To begin copying from the first byte, set the *Offset* argument to 0.
