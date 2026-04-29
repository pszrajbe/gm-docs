# Item Property

### Description

The **Item** property returns the indexed **AnimationProperty** object
from the collection.

### Syntax

object.**Item(ByVal vIndex as Variant)**

### Elements

**object**

Required. The **AnimationProperties** object.

**vIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The index of the item to be returned. The index can
be either a string (for name) or a numeric value. If the index is
invalid or does not exist, an exception is thrown. **Item** is the
default property of this object. The numeric index is 0 based.

### DataType

**AnimationProperty**
