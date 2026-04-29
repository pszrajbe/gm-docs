# NewMapWindow Method

### Description

The **NewMapWindow** method calls the command server\'s **AddView**
method on every active listener command that indicated (through its
listener mask) that it wanted to be notified when new map views are
created.

### Syntax

object.**NewMapWindow(*pViewWindow*)**

### Elements

**object**

Required. The **GMViewListeners** object.

**pViewWindow**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The pointer to the new view window.

### Remarks
