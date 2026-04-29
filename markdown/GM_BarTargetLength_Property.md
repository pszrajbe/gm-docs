# BarTargetLength Property

### Description

The **BarTargetLength** property sets or gets the length (in container
units) of the bar or ruler. As a result of setting this property, the
scale bar intervals increase or decrease to fit the new length.

### Syntax

object.**BarTargetLength**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read-write Double

### Remarks

The **BarTargetLength** property sets the length of the bar or ruler.
This length is independent of the **GMScaleBar** object\'s width.
Therefore, if the bar or ruler length exceeds the **GMScaleBar**
object\'s width, only the portion of the bar or ruler that fits within
the object width is visible.

This **BarTargetLength** property is unused if the
**UserDefinedIntervals** property is **True**. This property is a
"target" value for the maximum GMScaleBar width (excluding text). The
width may vary slightly due to an algorithm\'s calculation. For example,
the algorithm may select a length of 5 container units instead of 5.2
container units.
