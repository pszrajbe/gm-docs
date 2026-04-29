# Item Property

### Description

The **Item** property returns the indexed **StyleDefinition** object
from the collection.

### Syntax

object.**Item** (vIndex as Variant) as StyleDefinition

### Elements

**object**

Required. The **StyleDefinitions** object.

**vIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The index of the item to be returned. This can only
be a numeric index. If the index is invalid or does not exist, an
exception is thrown.

### DataType

StyleDefinition

### Remarks

Item is the default property of this object. The collection is 0 based.
