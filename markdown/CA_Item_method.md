# Item Method

### Description

The **Item** method returns the reference to the Catalog from the
collection.

### Syntax

object.**Item(*varIndex*)**

### Elements

**object**

Required. The **CatalogConnections** object.

**varIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The item is identified by its index if the varIndex
is long. If the varIndex is a BSTR , the item is identified by its name.

### Return Value

***DataType***: ICatalogConnection\*\*\
***Description***:

### Remarks

If there is no item corresponding to the given index, the method fails.
