# Remove Method

### Description

The **Remove** method removes the specified indexed item from the
collection and returns that removed item.

### Syntax

object.**Remove(*Index*)**

### Elements

**object**

Required. The **GMCollection** object.

**Index**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: An expression that specifies the position of an item
of the collection. If the expression is numeric, *Index* must be a
number from 1 to the value of the collection\'s **Count** property. If
the expression is a string, *Index* must correspond to the *Key*
argument specified when the item referred to was added to the
collection.

### Return Value

Variant - The Item removed from the collection.

### Remarks

None
