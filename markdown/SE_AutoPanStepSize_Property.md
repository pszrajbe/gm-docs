# AutoPanStepSize Property

### Description

The **AutoPanStepSize** property specifies the auto pan step size. This
property accepts a value that is a percentage of the window size
(expressed as a decimal). Valid values are 0 to 1 (100%). The default
value is 0.07.

### Syntax

object.**AutoPanStepSize**

### Elements

**object**

Required. The **AutoPanService** object.

### DataType

Read-write Double

### Remarks

The setting of the **AutoPanStepSize** property is ignored if the
**AutomaticStepSizeMode** property is **True**.
