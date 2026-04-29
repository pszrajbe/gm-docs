# Remove Method

### Description

The **Remove** method removes the Catalog connection, specified by the
index, from the collection.

### Syntax

object.**Remove(*varIndex*)**

### Elements

**object**

Required. The **CatalogConnections** object.

**varIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The item is identified by its index if the varIndex
is a long. If the varIndex is a BSTR, the item is identified by its
name.

### Remarks

If there is no item corresponding to the given index, the remove fails.
