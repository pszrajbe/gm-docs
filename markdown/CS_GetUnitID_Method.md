# GetUnitID Method

### Description

The **GetUnitID** method returns the unit identification number of a
specified unit. This method requires the unit type (time, distance, and
so forth) and the unit name (rad, m, and so forth) as input. This method
can also be made case-sensitive.

The value returned from the **GetUnitID** method is a Long value which
either corresponds to a *UnitConstants* entry (in the case of predefined
units) or was previously returned from a call to the
**AddUserDefinedUnit** method. Select the **Constant** button for a list
of applicable constant values.

### Syntax

object.**GetUnitID(*UnitType, UnitName, CaseFlag*)**

### Elements

**object**

Required. The **UnitsOfMeasure** object.

**UnitType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** UnitTypeConstants\
***Description:*** The measurement category (type).

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000103.htm) Select to display values for this
argument.

**UnitName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name (ft, in, and so forth) of the measurement
unit whose identification number is being returned.

**CaseFlag**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Specifes if the method is to be case sensitive. If
this argument is **True**, then the method is case sensitive.

### Return Value

***DataType:*** Long\
***Description:*** The unit identification number.

### Remarks
