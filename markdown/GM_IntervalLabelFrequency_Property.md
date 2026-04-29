# IntervalLabelFrequency Property

### Description

The **IntervalLabelFrequency** property sets or gets the number of
intervals between interval labels. Setting this property to 1 places an
interval label at every interval. Setting this property to 2, 3, or n
places an interval label at every other interval, every third interval,
and every nth interval, respectively.

### Syntax

object.**IntervalLabelFrequency**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Integer

### Remarks

Setting the **IntervalLabelFrequency** property to 0 results in only the
first interval\'s receiving an interval label.
