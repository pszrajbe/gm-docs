# Delete Method

### Description

The **Delete** method deletes an object, along with its references and
its child object instances, from the library.

### Syntax

object.**Delete(*bstrMoniker*)**

### Elements

**object**

Required. The **LibraryStorageService** object.

**bstrMoniker**

***I/O***: Input ***R/O***: Required ***DataType***: BSTR\
***Description***: A moniker that identifies the object to be deleted.
This delete operation deletes the object, along with all its child
object instances and all other objects that are referring to this
object, from the Library.

### Remarks
