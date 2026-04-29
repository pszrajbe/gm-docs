# Add Method

### Description

The **Add** method associates a new map view listener command to a map
view.

### Syntax

object.**Add(*pViewWindow, pCommand*)**

### Elements

**object**

Required. The **GMViewListeners** object.

**pViewWindow**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The map view with which the command is to be
associated.

**pCommand**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The new map view listener command to be added.

### Remarks

The attempt to add a command as a new view listener may cause other
conflicting commands of this view either to lose this view, or to be
forced to ignore events from this view temporarily.
