# StyleDefinition Property

### Description

The **StyleDefinition** property is the input and output style for the
dialog box.

### Syntax

Set Object.**StyleDefinition** = style\
Set style = Object.**StyleDefinition**

### Elements

**object**

Required. The **SelectStyleDialog** object.

### DataType

Read-write **StyleDefinition**

### Remarks

Setting this property before calling the **Show** method is optional.
The style provided through this property is initially loaded in the
Style frame, and the user will be able to adjust it in the dialog box.
If the property is not set, no style is initially pre-loaded in the
Style frame of the dialog box, and the user must select one from *Named
Styles* frame.
