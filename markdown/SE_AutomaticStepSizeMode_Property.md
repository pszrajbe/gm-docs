# AutomaticStepSizeMode Property

### Description

The **AutomaticStepSizeMode** property enables or disables automatic
calculation of steps. This property is a Boolean. If the property is
**True**, the step size increases as the cursor approaches the window
edge. If this property is **False**, the defined step size is always
used regardless of the distance between the cursor and the edge of the
window.

### Syntax

object.**AutomaticStepSizeMode**

### Elements

**object**

Required. The **AutoPanService** object.

### DataType

Read-write Boolean

### Remarks

Setting the **AutomaticStepSizeMode** property to **True** results in
the **AutoPanStepSize** property setting to be ignored.
