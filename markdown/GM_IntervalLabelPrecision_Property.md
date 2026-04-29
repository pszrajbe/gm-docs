# IntervalLabelPrecision Property

### Description

The **IntervalLabelPrecision** property sets or gets the decimal
precision to which the interval label values display. This property can
only be set if the **UserDefinedIntervals** property is **True**.

### Syntax

object.**IntervalLabelPrecision**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Integer

### Remarks

If the **UserDefinedIntervals** property is False and the
**DisplayScale** property value changes, the interval label precision
automatically adjusts.
