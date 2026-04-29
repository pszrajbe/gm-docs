# LoadCustomizedSettings Method

### Description

The **LoadCustomizedSettings** method replaces the current menus and
toolbars with the menus and toolbars defined in the specified xml file.

### Syntax

object.**LoadCustomizedSettings(*Filename*)**

### Elements

**object**

Required. The **Application** object.

**Filename**

***I/O***: Input ***R/O:*** Required ***DataType:*** BSTR\
***Description:*** The path and filename for the *.xml* file that
contains the menu and toolbar definitions.

### Remarks

If the settings contain commands that are not currently on the system,
the menu and/or toolbar entries for these commands are not displayed.

The *.xsd* files for customized settings are provided in the
\<GeoMedia\>\\Schemas folder.

*NOTE: This method only applied to GeoMediaClassic. It has been
deprecated for the ribbon bar.*
