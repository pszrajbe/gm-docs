# UnitsOfMeasure Property

### Description

The **UnitsOfMeasure** property specifies the **UnitsOfMeasure** object
which the control uses to display lists of available units.

### Syntax

object.**UnitsOfMeasure**

### Elements

**object**

Required. The **GMDefCoordSystemControl** object.

### DataType

Read/Write Object

### Remarks

This property is required to be set before calling the **Show** method
if either the Storage Space or Units and Formats tabs are enabled. The
**Show** method returns an error if the **UnitsOfMeasure** property has
not been set, and it is required. There is no default.
