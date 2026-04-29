# SaveToPRJFile Method

### Description

The **SaveToPRJFile** method writes the coordinate system definition
into a text file that contains ArcView-format well-known text. The saved
definition contains essential geodetic information such as system type,
storage unit, datum, and projection, but does not contain information
found in the **GUID**, **Name**, and **Description** properties or
information found in the **PaperSpace** and **UnitAndFormatSpec**
objects contained within the **CoordSystem**'s **RefSpaceMgr**.

### Syntax

object.**SaveToPRJFile(*FileName*)**

### Elements

**object**

Required. The **CoordSystem** object.

**FileName**

***I/O***: Input ***R/O***: Required ***DataType***: BSTR\
***Description***: The name of the file to which the coordinate system
definition is written.

### Remarks

If the file does not exist, it is created. If the file already exists,
its contents are overwritten. These files are typically called
Projection files and use the .*prj* extension. They can be used as input
to the **LoadFromFile** method.
