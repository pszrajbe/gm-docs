# NewDockableControl Method

### Description

The **NewDockableControl** method creates a new **DockableControl**
object.

### Syntax

object.**NewDockableControl(*ProgID, Caption, InitialDockedPosition,
RestrictionMask*)**

### Elements

**object**

Required. The **Application** object.

**ProgID**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The programmatic id of the control to be wrappered.

**Caption**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The caption for the dockable control window.

**InitialDockedPosition**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: It's initial docking position, whether docked top,
right, bottom, left or floating.

[![](list.gif){border="0" width="12"
height="11"}](GM_untitled00000215.htm) Select to display values for this
argument.

**RestrictionMask**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: A mask to restrict subsequent docking of the dockable
control window to either top, bottom, left, right or floating.

[![](list.gif){border="0" width="12"
height="11"}](GM_untitled00000217.htm) Select to display values for this
argument.

### Return Value

***DataType***: **DockableControl** object

### Remarks
