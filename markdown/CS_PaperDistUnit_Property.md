# PaperDistUnit Property

### Description

The **PaperDistUnit** property sets or gets the default unit for
entering and displaying paper distances. This property can be set to any
valid linear unit of measure as defined by the **UnitsOfMeasure** object
and constrained by the RAD **PaperUnitsConstants** enumeration.

### Syntax

object.**PaperDistUnit**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

### DataType

Read-write String

### Remarks

Setting the **PaperDistUnit** property to an invalid unit of measure
results in an error.
