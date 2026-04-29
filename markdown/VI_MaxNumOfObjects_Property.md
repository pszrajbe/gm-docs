# MaxNumOfObjects Property

### Description

The **MaxNumOfObjects** property sets or returns the maximum number of
objects that the **LocatedObjectsCollection** object can contain. The
default value is 25. Setting this property to a negative number means
there is no limit to the maximum number of objects this collection can
contain. Typically, this property is used to compensate for Map View
display range and zoom effects.

### Syntax

object.**MaxNumOfObjects**

### Elements

**object**

Required. The **LocatedObjectsCollection** object.

### DataType

Read-write Long

### Remarks

If the located objects collection has reached its limit, the **Delete**
or **Clear** method can remove previously located items.
