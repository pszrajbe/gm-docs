# CopyToLibrary Method

### Description

The **CopyToLibrary** method copies the object, along with its reference
tree, to the Library.

### Syntax

object.**CopyToLibrary(*pObj, bstrParentMoniker*)**

### Elements

**object**

Required. The **LibraryStorageService** object.

**pObj**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch\*\
***Description***: The pointer to an object instance to be copied to
Library. It may be an object of type **Connection**, **Query**,
**Legend**, **StyleDefinition**, **SpatialFilter**, **StyleFolder**,
**QueryFolder**, or **CatalogConnection**.

**bstrParentMoniker**

***I/O***: Input ***R/O***: Optional ***DataType***: BSTR\
***Description***: A moniker string that identifies a parent object in
the Library to which the object instance is copied. This is an important
input parameter when copying objects from the object folders. The
default parent for a **Query** object is the **QueryFolder** named
\"Queries.\" The default parent for a **QueryFolder** should be the
**QueryFolder** named \"Categories.\" The default parent for either a
**StyleDefinition** or a **StyleFolder** should be the top-level
**StyleFolder**.

### Return Value

***DataType***: BSTR\
***Description***: The
[RemoteReferenceMoniker](LB_RemoteReferenceMoniker.htm) which is
returned to the caller.

### Remarks

Note that the name of the object should not contain the \'\|\' character
(the \"OR\" character).
