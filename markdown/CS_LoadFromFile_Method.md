# LoadFromFile Method

### Description

The **LoadFromFile** method loads the coordinate system definition from
an ArcView .*prj* file, or from a file which contain an appropriate OLE
Structured Storage.

### Syntax

object.**LoadFromFile(*FileName*)**

### Elements

**object**

Required. The **CoordSystem** object.

**FileName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The name of the file from which the coordinate system
definition will be loaded.

### Remarks

The file from which the coordinate system definition is loaded may be
one of three types:

An ArcView .*prj* file. If so, reads and parses its flavor of well-known
text to obtain the coordinate system definition. That definition
contains essential geodetic information such as system type, storage
unit, datum, and projection. Properties such as **GUID**, **Name**,
**Description**, and the properties of the **PaperSpace** and
**UnitAndFormatSpec** objects contained within the **CoordSystem**'s
**RefSpaceMgr** are not a part of the .*prj* definition and are not
changed.

An OLE Structured Storage file which contains a specific coordinate
system substorage. These files often have a .*csf* extension. If so,
uses standard OLE functions and its IPersistStorage interface to read
the file.
