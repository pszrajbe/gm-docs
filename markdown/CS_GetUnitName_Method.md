# GetUnitName Method

### Description

The **GetUnitName** method returns the unit name for a specified unit
identification number. For example, the **GetUnitName** method returns
the name \"mm\" for a unit identification number of 61.

### Syntax

object.**GetUnitName(*UnitId*)**

### Elements

**object**

Required. The **UnitsOfMeasure** object.

**UnitId**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The unit identification number for the unit whose
name is to be returned. This value may be either a member of the
*UnitConstants* predefined list or the long value returned from a
previous call to the **AddUserDefinedUnit** method.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000104.htm) Select to display values for this
argument.

### Return Value

***DataType:*** String\
***Description:*** The name of the specified measurement unit.

### Remarks

A typical use of the **GetUnitName** method is within a loop to create a
list of measurement unit names for a selected unit category.
