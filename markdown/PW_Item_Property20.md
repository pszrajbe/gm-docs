# Item Property

\"\>

### Description

The **Item** property is a standard collection item iterator. It
provides iteration based on a numeric index into the collection. There
is not a \"name\"-based iterator.

### Syntax

object.**Item(*vIndex*)**

### Elements

**object**

Required. The **GClassObjects** interface.

**vIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The index of the item to be returned. The index is a
zero-based numeric index.

### DataType

Read/Write **GPersist**

### Remarks

Note that this property is influenced by the setting of the *ClassType*
parameter in the **GetSubClasses** and **GetBaseClasses** methods of the
**GPersistData** interface.

This property is the default property in VB.
