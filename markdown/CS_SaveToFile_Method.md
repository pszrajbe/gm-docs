# SaveToFile Method

### Description

The **SaveToFile** method writes the coordinate system definition to an
OLE Structured Storage file.

### Syntax

object.**SaveToFile(*FileName*)**

### Elements

**object**

Required. The **CoordSystem** object.

**FileName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The name of the file in which to write the coordinate
system definition.

### Remarks

This method writes to an OLE Structured Storage file. If the file does
not exist, it will be created. If the file already exists, its contents
will be overwritten.

These coordinate system files typically have a ".csf" extension. These
files are the same type as those created or edited by the **DefCSF**
executable, and may be used as input to the **CoordSystem.LoadFromFile**
method.
