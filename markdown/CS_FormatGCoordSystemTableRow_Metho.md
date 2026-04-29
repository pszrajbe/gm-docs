# FormatGCoordSystemTableRow Method

### Description

The **FormatGCoordSystemTableRow** method saves the coordinate system
definition into an array of variants representing a row in a GDO
coordinate system table. Units and formatting information contained in
the coordinate system's sub-objects are not a part of this definition
(they are not defined in the GDO specification for its coordinate system
table).

### Syntax

object.**FormatGCoordSystemTableRow(*RowFormat( )*)**

### Elements

**object**

Required. The **CoordSystem** object.

**RowFormat ( )**

***I/O***: Input ***R/O***: Required ***DataType***: Variant Array\
***Description***: An array of variants representing a row in a GDO
coordinate system table. This array must be allocated by the caller and
sized according to the definition of the GDO coordinate system table.

### Remarks

The use of the Variant array argument is an exception to OLE Automation
rules that can cause problems in certain cases for Automation
programming hosts. In VB, for example, if a **CoordSystem** object is
strong-typed ("Dim VariableName As CoordSystem"), then an attempt to
call the **FormatGCoordSystemTableRow** method with this variable will
not compile. This can be worked around in VB by declaring the variable
"As Object" (weak-typed) or by using a temporary weak-typed variable.
