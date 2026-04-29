# CreatePersistInstance Method

### Description

The **CreatePersistInstance** method creates a new instance of a persist
object. The *ProgID* parameter designates which object to create, and
the *pParent* parameter indicates which object is the parent or owner of
this object. If the *pParent* parameter is Nothing, the object is
assumed to be a root object.

### Syntax

object.**CreatePersistInstance(*ProgID, pParent*)**

### Elements

**object**

Required. The **GPersistMgr** interface.

**ProgID**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

**pParent**

***I/O***: Input ***R/O***: Required ***DataType***: **GPersist**\
***Description***:

### Return Value

***DataType***: Object\
***Description***:

### Remarks

There can only be one root object. Some objects returned may not support
the **GPersist** interface. If an object does not support the
**GPersist** interface, it does not mean that the object is not
persistable, but it implies that the object does not have any
persistable properties. Currently, all objects are required to support
persistence. Note that if the object does support persistence, then the
**IsValidParentObject** method is called to validate that the object can
be added as a child of the parent object.
