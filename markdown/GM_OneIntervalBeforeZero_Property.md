# OneIntervalBeforeZero Property

### Description

The **OneIntervalBeforeZero** property specifies whether the label at
the beginning of the first interval is set to the interval length rather
than to zero.

### Syntax

object.**OneIntervalBeforeZero**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Boolean

### Remarks

The style for many scale bars is to have the label of the first interval
equal to the length of the interval instead of starting with 0. When
this occurs, 0 is used as the label for the second interval.

The default value for this property is False for both new and existing
scale bars.
