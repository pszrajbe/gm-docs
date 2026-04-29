# CreateLink Method

### Description

The **CreateLink** method performs a deep copy, but maintains a link
back to the original object that it is copying. As a result of this, the
**Link** property of the output **StyleDefinition** object points back
to the original **StyleDefinition** object. The **CreateLink** method
creates a form of inheritance by allowing changes to the base style
definition object to be known by the linked **StyleDefinition** object.

### Syntax

object.**CreateLink ( )**

### Elements

**object**

Required. The **StyleDefinition** object.

### Return Value

***DataType***: StyleDefinition\
***Description***:

### Remarks

All properties of this object are carried through to the output style
until they are overridden by editing the style property object.
Properties also can be removed or added. If a style property that was
linked back to another style property object was removed, it can only be
linked back in by creating a new linked object.
