# AutomaticStepResponseFactor Property

### Description

The **AutomaticStepResponseFactor** property controls how the automatic
step size responds to cursor at the edge of a window. This property
accepts a value greater than 0.0. A value greater than 1.0 increases the
response (larger steps). A value less than 1.0 decreases the response
(smaller steps).

### Syntax

object.**AutomaticStepResponseFactor**

### Elements

**object**

Required. The **AutoPanService** object.

### DataType

Read-write Double

### Remarks

The **AutomaticStepSize** property must be **True** for the
**AutomaticStepResponseFactor** property setting to take effect.
