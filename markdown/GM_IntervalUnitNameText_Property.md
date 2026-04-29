# IntervalUnitNameText Property

### Description

The **IntervalUnitNameText** property specifies the text that is placed
to represent the units of the scale bar.

### Syntax

object.**IntervalUnitNameText**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write String

### Remarks

This property contains the text string that represents the unit of the
scale bar.

For new instances of the scale bar, the default for this property is
\"Kilometers.\"

When versions of the scale bar prior to 5.2 are read from persistence,
the value of the former **IntervalUnitOfMeasure** property is assigned
as the default.
