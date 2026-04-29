# Delete Method

### Description

The **Delete** method deletes the object.

### Syntax

object.**Delete(*Name*)**

### Elements

**object**

Required. The **GFields**, **GIndexes**, or **GTableDefs** object.

**Name**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the object to delete from the collection.

### Remarks

A field can be deleted if it does not have any indices assigned to it.

The **Delete** method on an **GIndexes** collection can only be used if
the **GTableDef.[Updatable](GD_Updatable_Property.htm)** property of the
containing **GTableDef** object is **True**.
