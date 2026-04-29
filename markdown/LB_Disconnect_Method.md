# Disconnect Method

### Description

The **Disconnect** method closes the **LibraryConnection**.

### Syntax

object.**Disconnect(*deletion_flag*)**

### Elements

**object**

Required. The **LibraryConnection** object.

**deletion_flag**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT_BOOL\
***Description***: Specifies whether or not to purge the entire library
object space. By default, this value is False.

### Remarks

Releases the library object. The **LibraryConnection** will be in closed
state. If the *deletion_flag* parameter is set to True, this method
purges the entire library object space. It deletes all of the library
objects and the entire (metadata) layout of the library object space.
