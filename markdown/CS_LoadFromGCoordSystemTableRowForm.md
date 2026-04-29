# LoadFromGCoordSystemTableRowFormat Method

### Description

The **LoadFromGCoordSystemTableRowFormat** method loads the coordinate
system definition from an array of variants representing a row in a GDO
database's Coordinate System table. The retrieved data defines the
**CoordSystem** object accordingly and overwrites its current
definition. Units and formatting information contained in the coordinate
system's sub-objects are not a part of this definition (they are not
defined in the GDO specification for its coordinate system table).

### Syntax

object.**LoadFromGCoordSystemTableRowFormat(*RowFormat( )*)**

### Elements

**object**

Required. The **CoordSystem** object.

**RowFormat ( )**

***I/O***: Input ***R/O***: Required ***DataType***: Variant Array\
***Description***: A variant array representing a row in a GDO database
table. This array consists of fields from a row in a recordset, where
the recordset was extracted from the Coordinate System table of a GDO
database.

### Remarks

The use of the Variant array argument is an exception to OLE Automation
rules that can cause problems in certain cases for Automation
programming hosts. In VB, for example, if a **CoordSystem** object is
strong-typed ("Dim VariableName As CoordSystem"), then an attempt to
call the **LoadFromGCoordSystemTableRowFormat** method with this
variable will not compile. This can be worked around in VB by declaring
the variable "As Object" (weak-typed) or by using a temporary weak-typed
variable.
