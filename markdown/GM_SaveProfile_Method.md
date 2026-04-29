# SaveCustomizedSettings Method

### Description

The **SaveCustomizedSettings** method writes the current menu and
toolbar definitions to the specified *.xml* file.

### Syntax

object.**SaveCustomizedSettings(*FileName*)**

### Elements

**object**

Required. The **Application** object.

**FileName**

***I/O***: Input ***R/O:*** Required ***DataType:*** BSTR\
***Description:*** The path and filename for the *.xml* file. The
current user must have write access to this file and folder.

### Remarks

The *.xsd* files for customized settings are provided in the
\<GeoMedia\>\\Schemas folder.

*NOTE: This method only applied to GeoMediaClassic. It has been
deprecated for the ribbon bar.*
