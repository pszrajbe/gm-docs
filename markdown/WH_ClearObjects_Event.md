# ClearObjects Event

### Description

The **ClearObjects** event notifies listeners (for example, the custom
view) that **Document.SelectedObjects** has been cleared.

### Syntax

object\_**ClearObjects()**

### Elements

**object**

Required. The **DocSelectedObjects** object.

### Remarks

The custom view may respond to this event and clear its own selected
objects collection to be consistent with the other windows (for example,
the MapWindow and the DataWindow).
