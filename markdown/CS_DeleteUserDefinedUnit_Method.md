# DeleteUserDefinedUnit Method

### Description

The **DeleteUserDefinedUnit** method deletes a user-specified unit. A
user-specified unit is a measurement unit created by the
**AddUserDefinedUnit** method.

The **DeleteUserDefinedUnit** method requires the unit category (type),
unit identification number, and the application name and version
information as input arguments. The unit category and unit
identification number specify the measurement unit to delete. The
application name and version allow the method to locate the information
to delete in the registry.

### Syntax

object.**DeleteUserDefinedUnit(*UnitType, UnitID, AppName,
AppVersionStr*)**

### Elements

**object**

Required. The **UnitsOfMeasure** object.

**UnitType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** UnitTypeConstants\
***Description:*** The measurement category (type).

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000103.htm) Select to display values for this
argument.

**UnitId**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long
***Description:*** The unit identification number of the user-defined
unit to delete.

**AppName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String
***Description:*** The application name string. This argument helps
determine the registry path for measurement unit information.

**AppVersionStr**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String Description:
The application version string. This argument helps determine the
registry path for measurement unit information.

### Remarks

Only units previously created via the **AddUserDefinedUnit** method may
be deleted. An attempt to delete using a UnitID of a predefined unit
will produce an error.
