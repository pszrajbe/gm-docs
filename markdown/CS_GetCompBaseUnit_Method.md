# GetCompBaseUnit Method

### Description

The **GetCompBaseUnit** method returns the Long value of the unit
constant corresponding to a specified unit category\'s base unit. For
example, the base unit for the distance unit category is meters.
Therefore, the **GetCompBaseUnit** method returns a value of 59
(*igDistanceMeter*) for a unit type of 1 (*igUnitDistance*).

### Syntax

object.**GetCompBaseUnit(*UnitType*)**

### Elements

**object**

Required. The **UnitsOfMeasure** object.

**UnitType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** UnitTypeConstants\
***Description:*** The measurement category (type).

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000103.htm) Select to display values for this
argument.

### Return Value

***DataType:*** Long\
***Description:*** The numeric value (unit identification number) for
the constant corresponding to the base unit.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000104.htm) Select to display possible return
values.

### Remarks
