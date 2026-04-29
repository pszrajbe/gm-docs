# IsExactlyIdentical Method

### Description

The **IsExactlyIdentical** method compares all defining characteristics
of two **CoordSystem** objects. The first **CoordSystem** object is the
object on which the **IsExactlyIdentical** method is invoked. The second
**CoordSystem** object is supplied as an argument.

The result of the comparison is a returned Boolean value. If this value
is **True**, the **CoordSystem** objects are exactly identical. If this
value is **False**, the **CoordSystem** objects differ. Exactly
identical is defined to mean that all properties of the two coordinate
systems (and their contained objects) are identical.

### Syntax

object.**IsExactlyIdentical(*pCoordSystem, pIsExactlyIdentical*)**

### Elements

**object**

Required. The **CoordSystem** object.

**pCoordSystem**

***I/O:*** Input ***R/O:*** Required ***DataType:*** CoordSystem Object\
***Description:*** The **CoordSystem** object with which to compare.

**pIsExactlyIdentical**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Returns a **True** value if the coordinate systems
are exactly identical. Otherwise, this argument returns a **False**
value.

### Remarks
