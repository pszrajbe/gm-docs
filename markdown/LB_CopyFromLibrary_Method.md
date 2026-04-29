# CopyFromLibrary Method

### Description

The **CopyFromLibrary** method creates and returns the deep copy of an
object instance from the library, and copies all of the objects that are
referenced by the created object to the target collections (specified by
the properties of **LIbraryStorageService**).

### Syntax

object.**CopyFromLibrary(*bstrMoniker, bAttachMoniker*)**

### Elements

**object**

Required. The **LibraryStorageService** object.

**bstrMoniker**

***I/O***: Input ***R/O***: Required ***DataType***: BSTR\
***Description***: The
[RemoteReferenceMoniker](LB_RemoteReferenceMoniker.htm) that is used to
bind to an object instance from the library.

**bAttachMoniker**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT_BOOL\
***Description***: Specifies whether or not to set the **Moniker**
property on the output object. This is an optional argument and is set
to VARIANT_TRUE by default, meaning that every copy of the object
instance created from the library will have an appropriate **Moniker**
property set.

### Return Value

***DataType***: IDispatch\
***Description***: The copy of the object instance (that exists in the
library).

### Remarks

Performs the object bind operation using the object source information
that is available in the moniker object, and returns a deep copy of the
object. The caller receives the copy and should configure it into the
target object space.

If *bAttachMoniker* is set to VARIANT_FALSE, the output object will not
have the **Moniker** property set, and it will become a true local
instance in the target object space in which it is included.
