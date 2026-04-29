# Append Method

### Description

The **Append** method appends an existing **StyleDefinition** object to
the collection. The **StyleDefinition** object is appended to the
collection before the index value is given. If the index value is one
greater than the index of the last item in the collection, or if the
index is not provided, the item is appended to the end of the
collection.

### Syntax

object.**Append(*pDefinition, vBeforeIndex*)**

### Elements

**object**

Required. The **StyleDefinitions** object.

**pDefinition**

***I/O***: Input ***R/O***: Required ***DataType***:
**StyleDefinition**\
***Description***:

**vBeforeIndex**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***:

### Return Value

***DataType***: Nothing\
***Description***:

### Remarks

The style definition can be added into one collection only, and it
cannot be added twice into the same collection.
