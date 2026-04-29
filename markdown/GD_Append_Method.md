# Append Method

### Description

The **Append** method adds an object to a collection object. For
example, the **Append** method adds a new **GField** object to the
**GFields** collection object. Appended objects become persistent
(stored in the database).

### Syntax

object.**Append(*Object*)**

### Elements

**object**

Required. The **GFields**, **GIndexes**, or **GTableDefs** collection
object.

**Object**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The object to append to the collection.

### Remarks

The **Append** method on an **GIndexes** collection can only be used if
the **GTableDef.[Updatable](GD_Updatable_Property.htm)** property of the
containing **GTableDef** object is **True**.
