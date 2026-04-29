# LoadUserDefinedUnits Method

### Description

The **LoadUserDefinedUnits** method reads the user-defined measurement
units from the registry and adds them to the applicable unit categories.

### Syntax

object.**LoadUserDefinedUnits(*AppName, AppVersionStr*)**

### Elements

**object**

Required. The **UnitsOfMeasure** object.

**AppName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The application name string. This argument helps
determine the registry path for measurement unit information.

**AppVersionStr**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The application version string. This argument helps
determine the registry path for measurement unit information.

### Remarks

Typically the **LoadUserDefinedUnits** method is called once during
application startup, so that any user-defined units previously added to
the application will be available during the current session.
