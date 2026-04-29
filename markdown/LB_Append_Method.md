# Append Method

### Description

The **Append** method appends new **LibraryConnection** object to the
collection.

### Syntax

object.**Append(*LibConnObject*)**

### Elements

**object**

Required. The **LibraryConnections** object.

**LibConnObject**

***I/O***: Input ***R/O***: Required ***DataType***:
LibraryConnection\*\
***Description***: The **LibraryConnection** object to be appended.

### Remarks

The **Append** method raises an exception if a **LibraryConnection**
object with the specified name already exists or if the library
connection being added has no name specified.
