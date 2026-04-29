# IntervalLength Property

### Description

The **IntervalLength** property sets or gets the length that one
interval in the scale bar represents. This property can only be set if
the **UserDefinedIntervals** property is True.

### Syntax

object.**IntervalLength**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read-only Double

### Remarks

If the **UserDefinedIntervals** property is False, the value of the
**IntervalLength** property is calculated from the **DisplayScale**
property value, **IntervalUOMToMeters** property value, and an
algorithm. This algorithm calculates the number of intervals and
interval length that fills 20% of the screen width without overlapping
labels or creating intervals that are too small.
