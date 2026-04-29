# HeightUnit Property

### Description

The **HeightUnit** property sets or gets the default unit for entering
and displaying heights. Heights include the third dimension for
geographic coordinates and projected coordinates (except for the Local
Space Rectangular). This property can be set to any valid linear unit of
measure as defined by the **UnitsOfMeasure** object.

### Syntax

object.**HeightUnit**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

### DataType

Read-write String

### Remarks

Setting the **HeightUnit** property to an invalid unit of measure
results in an error.
