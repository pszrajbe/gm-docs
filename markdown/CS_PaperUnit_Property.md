# PaperUnit Property

### Description

The **PaperUnit** property sets or gets the default unit for entering
and displaying paper X and Y coordinates. This property can be set to
any valid linear unit of measure as defined by the **UnitsOfMeasure**
object and constrained by the RAD **PaperUnitsConstants** enumeration.

### Syntax

object.**PaperUnit**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

### DataType

Read-write String

### Remarks

Setting the **PaperUnit** property to an invalid unit of measure results
in an error.
