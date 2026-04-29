# IsValidParentObject Method

### Description

The **IsValidParentObject** method takes a parent object as input and
determines whether it can be a child of the input parent object. This
implies that the parent object should also be able to have this object
as a child.

### Syntax

object.**IsValidParentObject(*objParentObject*)**

### Elements

**object**

Required. The **GPersist** interface.

**objParentObject**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***:

### Return Value

***DataType***: Boolean\
***Description***:

### Remarks

The parent object is the object that would own this object. The return
value is True if this object can hook up to the parent object, and it is
False if this object cannot be hooked up to the parent object.
