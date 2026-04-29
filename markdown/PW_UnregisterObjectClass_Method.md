# UnregisterObjectClass Method

### Description

The **UnregisterObjectClass** method removes an object class that is
identified by the object class ProgID. An object can be removed only if
there are no object instances saved in the storage of its type.

### Syntax

object.**UnregisterObjectClass(*sProgID*)**

### Elements

**object**

Required. The **GPersistMgr** interface.

**sProgID**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

### Remarks

The surrogate object that was registered on behalf of this object will
not be unregistered. The user must explicitly unregister this object.
