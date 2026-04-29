# Remove Method

### Description

The **Remove** method removes a specified **Accelerator** or
**MenuItem** object from its collection. The object\'s index number is a
required input for this method. It identifies the object to remove.

### Syntax

object.**Remove(*nIndex*)**

### Elements

**object**

Required. The **Accelerators** or **MenuItems** collection object.

**nIndex**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The index number (within the collection) of the
object to remove.

### Remarks

The **Remove** method only removes the object from its collection. It
does not delete the object.
