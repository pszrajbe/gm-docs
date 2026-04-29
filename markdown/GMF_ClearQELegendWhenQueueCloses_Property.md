# ClearQELegendWhenQueueCloses Property

### Description

The **ClearQELegendWhenQueueCloses** property indicates whether or not
to clear the *Queuing map window* legend of all legend entries when a
queue closes.

### Syntax

object.**ClearQELegendWhenQueueCloses**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

### DataType

Read-Write Boolean

True - Removes all the legend entries when the active queue is closed or
switched to another queue.

False - Removes only the item legend entries. The legend entries placed
by the user will remain.

### Remarks

This property is required. The default value is False. This property is
controlled from the **Clear Queuing map window legend when queue
closes** check box on the **General** tab of the **Queuing Options**
dialog box.
