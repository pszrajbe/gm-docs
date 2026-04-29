# SelectBehavior Property

### Description

The **SelectBehavior** property sets the selection behavior of the
specified map view by assigning a Long value or name for the select
behavior constant. This property also returns a Long value representing
the current select behavior of the specified window.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**SelectBehavior**

### Elements

**object**

Required. The **GMMapview** object.

### DataType

Read-write Long

### Remarks

Note that setting this property does not immediately invoke the
corresponding behavior. However, during subsequent refreshes of the
window, the property will then take effect.

Therefore, to have the desired select behavior immediately take effect,
you must invoke the appropriate method (**FitSelectedObjects** or
**CenterSelectedObjects**) as well as invoke the **Refresh** method.
However, during subsequent changes to the select set, the property will
then take effect.
