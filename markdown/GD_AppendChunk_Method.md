# AppendChunk Method

### Description

The **AppendChunk** method appends data from a string expression to a
memo or OLE object in the **GFields** collection of a **GRecordset**
object. Typically, the **AppendChunk** method is used to access data in
an OLE object field larger than 64K (the size limit for String data
types).

### Syntax

object.**AppendChunk(*Val*)**

### Elements

**object**

Required. A **GField** object whose **Type** property is set to
*gdbMemo* or *gdbLongBinary*.

**Val**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The information to append to the **GField** object.
This information is a string expression or a variable.

### Remarks

The **AppendChunk** method cannot be used for a **GField** object with a
type of *gdbSpatial* or *gdbGraphic*. Instead, use the
[**Value**](GD_Value_Property.htm) property.

The initial **AppendChunk** writes data to the field regardless of
whether the record already contains data (existing data is overwritten).
Subsequent calls to the **AppendChunk** method within a single edit adds
to the data.
