# StyleClass Property

### Description

The **StyleClass** property is the StyleClass of the style object that
can be returned from the dialog box.

### Syntax

Object.**StyleClass** = lngType\
lngType = Object.**StyleClass**

### Elements

**object**

Required. The **SelectStyleDialog** object.

### DataType

Read-write enum

### Remarks

Required if **StyleDefinition** property is not set. Otherwise, the
**StyleClass** property of the given **StyleDefinition** is used by the
dialog box.

Possible property values are as follows:

- gmssdStyleClassPoint - 1\
- gmssdStyleClassLinear - 2\
- gmssdStyleClassArea - 3\
- gmssdStyleClassCompound - 4\
- gmssdStyleClassText - 5\
- gmssdStyleClassImage - 6\
- gmssdStyleClassFill - 7\
