# GetBaseClasses Method

### Description

The **GetBaseClasses** method returns the base class objects from which
this object inherits.

### Syntax

object.**GetBaseClasses(*lClassType*)**

### Elements

**object**

Required. The **GPersistData** interface.

**lClassType**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***:

### Return Value

***DataType***: **GClassObjects**\
***Description***: Collection of **GClassObjects**

### Remarks

Currently, there is only one class type defined in the AFM. It is
defined in the ClassTypeConstants, and its value is gmctInherited = 1.
