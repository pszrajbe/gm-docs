# GetSubClasses Method

### Description

The **GetSubClasses** method returns the class objects that have the
object as a base class.

### Syntax

object.**GetSubClasses(*lClassType*)**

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
