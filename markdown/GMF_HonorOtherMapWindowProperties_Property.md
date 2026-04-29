# HonorOtherMapWindowProperties Property

### Description

The **HonorOtherMapWindowProperties** property indicates whether or not
to honor the other map window properties of *center at current scale* or
*zoom and fit* during the navigation through a queue.

### Syntax

object.**HonorOtherMapWindowProperties**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

### DataType

Read-Write Boolean

True - If other map windows have the **Center at current scale** or
**Zoom and fit** window property set during queue navigation, the view
of the other map windows will be changed to center or zoom-in on the
queue item.

False - The other map window views will not change.

### Remarks

This property is required. The default Value is False. This property is
controlled from the **Honor setting from Map Window Properties during
queue navigation** check box on the **View** tab on the **Queuing
Options** dialog box.
