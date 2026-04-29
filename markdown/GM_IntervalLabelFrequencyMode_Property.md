# IntervalLabelFrequencyMode Property

### Description

The **IntervalLabelFrequencyMode** property lets you define the
frequency in which interval labels are placed on the scale bar.

### Syntax

object.**IntervalLabelFrequencyMode**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Long

### Remarks

This property lets you determine how the labels are spaced along the
scale bar, either by choosing from predefined locations or by specifying
a mode that lets you determine the number of intervals in between the
interval labels. Click **Constants** to see the valid values, which are
defined in *LabelFrequencyModeConstants*.

If the mode is set to *gmsbUserDefinedFrequency*, the control uses the
**IntervalLabelFrequency** property to determine the number of intervals
between each label.

For both new instances and when reading older versions of the scale bar
from persistence, the default for this property is
*gmslfUserDefinedFrequency*.
