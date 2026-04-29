# ConvertUnitToUnit Method

### Description

The **ConvertUnitToUnit** method converts a value from one unit of
measure to another unit of measure, for example, feet to meters. This
method requires the unit category (distance, area, volume, and so
forth), the value to convert, and the input and output units for input.

Input and output units are specified by constants. Acceptable constants
depend on the specified unit category. Refer to the **Remarks** section
for information on determining acceptable units.

### Syntax

object.**ConvertUnitToUnit(*UnitType, ValueIn, UnitIDFrom, UnitIDTo*)**

### Elements

**object**

Required. The **UnitsOfMeasure** object.

**UnitType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** UnitTypeConstants\
***Description:*** The measurement category (type).
[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000103.htm) Select to display values for this
argument.

**ValueIn**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The value to convert.

**UnitIDFrom**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The unit identification number corresponding to the
unit (meters, feet, radians, and so forth) of the input value. This
value must be for a unit that is applicable for the unit category
specified by the *UnitType* argument. This value may be either a member
of the *UnitConstants* predefined list or the long value returned from a
previous call to the **AddUserDefinedUnit** method.

**UnitIDTo**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The unit identification number corresponding to the
unit (meters, feet, radians, and so forth) of the output (converted)
value. This value must be for a unit that is applicable for the unit
category specified by the *UnitType* argument. This value may be either
a member of the *UnitConstants* predefined list or the long value
returned from a previous call to the **AddUserDefinedUnit** method.

### Return Value

***DataType:*** Double

***Description:*** The converted value

### Remarks

The input and output units must both belong to the specified unit
category. For example, feet and meters are both acceptable units for the
distance unit category, but not for the mass unit category.

The [**GetUnitIDs**](CS_GetUnitIDs_Method.htm) method returns a list of
acceptable units for a specified unit category. This method creates a
[**UnitIDs**](CS_UnitIDs_Object.htm) collection object. The
[**UnitIDs.Count**](CS_Count_Property.htm) property returns the total
number of units applicable to the unit category. The **UnitIDs.Item**
method can returns individual unit identification numbers (unit names
can be returned by supplying a unit identification as an argument to the
[**GetUnitName**](CS_GetUnitName_Method.htm) method) .
