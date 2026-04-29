# IntervalUOMToMeters Property

### Description

The **IntervalUOMToMeters** property sets or gets the number of meters
in the unit of measure that is named by the **IntervalUnitOfMeasure**
property.

### Syntax

object.**IntervalUOMToMeters**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Double

### Remarks

The **IntervalUOMToMeters** property affects the scale bar in different
ways, depending on the setting of the **UserDefinedIntervals** property.
If user-defined intervals are used, the **IntervalUOMToMeters** property
changes the interval display length to compensate for a change in the
UOM-to-meters display ratio.

If user-defined intervals are not used, the **IntervalUOMToMeters**
property adjusts the interval label values and precision to compensate
for a change in the UOM-to-meters display ratio. The interval length and
overall length may change slightly due to the internal scale bar display
algorithm.
