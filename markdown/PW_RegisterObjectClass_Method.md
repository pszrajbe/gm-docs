# RegisterObjectClass Method

### Description

The **RegisterObjectClass** method writes the information about an AFM
component into the metadata storage. This method must be called before
an object instance can be created in the metadata storage.

### Syntax

object.**RegisterObjectClass(*sProgID, bstrObjectTypeName,
sSurrogateProgID*)**

### Elements

**object**

Required. The **GPersistMgr** interface.

**sProgID**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

**bstrObjectTypeName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

**sSurrogateProgID**

***I/O***: Input ***R/O***: Optional ***DataType***: String\
***Description***:

### Remarks

If the surrogate object is not registered, it is automatically
registered. If the object being registered already exists, it is updated
to the value that is passed in for the surrogate. If the version of the
object has changed, a new entry is registered for this object. The
*bstrObjectTypeName* will be used to determine the name of the
repository, which holds the metadata of this object\'s type.
