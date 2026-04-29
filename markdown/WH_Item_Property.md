# Item Property

### Description

The **Item** property is the specified indexed item in the collection.

### Syntax

object.**Item(*Index*)**

### Elements

**object**

Required. The **GMCollection** object.

**Index**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: An expression that specifies the position of an item
of the collection. If the expression is numeric, *Index* must be a
number from 1 to the value of the collection\'s **Count** property. If a
string expression, *Index* must correspond to the *Key* argument
specified when the item being referred to was added to the collection.

### DataType

Read-Write Variant

### Remarks

This property is the object\'s default property, so that *object(Index)*
syntax is also valid.
