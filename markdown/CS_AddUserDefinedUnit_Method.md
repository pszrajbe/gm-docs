# AddUserDefinedUnit Method

### Description

The **AddUserDefinedUnit** method defines a unit of measure that is not
available in the set of predefined units. This method adds the new unit
to a specified unit category (type).

Besides the unit category, the **AddUserDefinedUnit** method requires a
conversion factor. The conversion factor is the ratio between the unit
being defined and the unit category\'s base unit of measure (such as
meters). The return value of this property is the number of base units
that equals one of the new user-defined unit. Furthermore, an offset can
be specified.

The last requirement for defining a new unit is the application name and
version number. These values help define the registry path where the
information will be stored, which allows the
[**LoadUserDefinedUnits**](CS_LoadUserDefinedUnits_Method.htm) method to
locate the new unit information through the registry during subsequent
invocations of the application.

### Syntax

object.**AddUserDefinedUnit(*UnitType, UnitName, NumCompBaseUnits,
UnitOffset, AppName, AppVersionStr*)**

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
***Description:*** The name for the unit being added.

**NumCompBaseUnits**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** A conversion factor between the unit being added and
the base unit of the measurement category. The base unit is multiplied
by the value supplied in this argument. For example, if the measurement
category is linear (base units are meters), a value of 1.5 defines the
new unit as 1.5 times the length of a meter.

**Note:** The [**GetCompBaseUnit**](CS_GetCompBaseUnit_Method.htm)
method returns the base unit.

**UnitOffset**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Provides an offset to the conversion. For example,
converting between Celsius and Fahrenheit requires an offset of 32. Most
units do not require an offset. Therefore, set this argument to zero.

**AppName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The application name string. This argument helps
determine the registry path for measurement unit information.

**AppVersionStr**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The application version string. This argument helps
determine the registry path for measurement unit information.

### Return Value

***DataType:*** Long\
***Description:*** The (newly generated) unit identification number for
the new unit

### Remarks
