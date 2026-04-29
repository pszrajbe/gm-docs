# PaperAreaUnit Property

### Description

The **PaperAreaUnit** property sets or gets the default unit for
entering and displaying paper areas. This property can be set to any
valid area unit of measure as defined by the **UnitsOfMeasure** object
and constrained to be a "squared" version of the (linear) RAD
**PaperUnitsConstants** enumeration.

### Syntax

object.**PaperAreaUnit**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

### DataType

Read-write String

### Remarks

Setting the **PaperAreaUnit** property to an invalid unit of measure
results in an error.
