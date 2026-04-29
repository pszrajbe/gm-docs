# Show Method

### Description

The **Show** method shows the **Style Properties** dialog box on the
screen.

### Syntax

Call Object.**Show()**

### Elements

**object**

Required. The **StylePropertiesDialog** object.

### Return Value

***DataType***: *vbOK* if the user closed the dialog box with the **OK**
button; *vbCancel* otherwise.\
***Description***:

### Remarks

The client always has to fetch the style from the **StyleDefinition**
property if the **Show** method returns *vbOK* because the input style
object could be replaced by another style object.
