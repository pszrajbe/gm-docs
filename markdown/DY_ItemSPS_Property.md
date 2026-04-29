# Item Property

### Description

The **Item** property returns the indexed **StyleProperty** object from
the collection.

### Syntax

object.**Item(*vIndex*)**

### Elements

**object**

Required. The **StyleProperties** object.

**vIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The index of the item to be returned. This can be
either a numeric index or a string index that represents the name of the
**StyleProperty** object. If the index is invalid or does not exist, an
exception is thrown.

### DataType

**StyleProperty**

### Remarks

Item is the default property of this object. The numeric index is 0
based.
