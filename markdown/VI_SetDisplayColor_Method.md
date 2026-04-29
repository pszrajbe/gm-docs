# SetDisplayColor Method

### Description

The **SetDisplayColor** method sets the display color of the
**DisplayedObjects** object. This method can be used to independently
set the color of the highlighted objects and the color of the selected
objects. To set the color, extend the

Set

DisplayColor method to the **GMMapview**.**HighlightedObjects** or the
**GMMapview**.**MapviewSelectedObjects** property.

### Syntax

object.**SetDisplayColor(*displayColor*)**

### Elements

**object**

Required. The **DisplayedObjects** object.

**displayColor**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The Long value of the color to assign to the selected
or highlighted objects. This argument accepts the RGB(red, green, blue)
function.

### Remarks
