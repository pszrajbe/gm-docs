# DisplayScale Property

### Description

The **DisplayScale** property sets or returns the ratio of one inch on
screen to the number of inches on the ground.

Do not set the **Display** property to less than 1. Otherwise, an error
results.

### Syntax

object.**DisplayScale**

### Elements

**object**

Required. The **GMMapview** object.

### DataType

Read-write Double

### Remarks

Setting the display scale automatically changes the internal view
matrix.

Display scale changes may not be visible until after the **Refresh**
method is called.
