# IntervalUnitID Property

### Description

The **IntervalUnitID** property specifies the ID that is defined in the
**UnitsOfMeasure** object that corresponds to the units that are
represented by the scale bar.

### Syntax

object.**IntervalUnitID**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Long

### Remarks

This property contains the ID of the units of the scale bar.

For new instances of the scale bar, the default value for this property
is 63 (Kilometers).

When versions of the scale bar prior to 5.2 are read from persistence,
the value of this property is set to the ID that corresponds to the unit
specified by the former **IntervalUnitOfMeasure** property if the
**UnitsOfMeasure** object from the GeoMedia application is available. If
it is not, the property defaults to 63.
