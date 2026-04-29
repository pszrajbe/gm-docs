# Add Method

### Description

The **Add** method adds the specified item to the collection.

### Syntax

object.**Add(*Item, Key, Before, After* )**

### Elements

**object**

Required. The **GMCollection** object.

**Item**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The new item to be added to the collection.

**Key**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: A character string that can be used instead of a
positional index to access a member of the collection.

**Before**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: An expression that specifies a relative position in
the collection. The item to be added is placed in the collection before
the item identified by the *Before* argument. If the expression is
numeric, *Before* must be a number from 1 to the value of the
collection\'s **Count** property. If the expression is a string,
*Before* must correspond to the *Key* specified when the item being
referred to was added to the collection. You can specify a *Before*
position or an *After* position, but not both. If neither is specified,
the item to be added is placed at the end of the collection.

**After**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: An expression that specifies a relative position in
the collection. The item to be added is placed in the collection after
the item identified by the *After* argument. If numeric, *After* must be
a number from 1 to the value of the collection\'s **Count** property. If
a string, *After* must correspond to the *Key* specified when the item
being referred to was added to the collection. You can specify a
*Before* position or an *After* position, but not both. If neither is
specified, the item to be added is placed at the end of the collection.

### Return Value

None

### Remarks

None
