# IsEssentiallyIdentical Method

### Description

The **IsEssentiallyIdentical** method compares certain characteristics
of two **CoordSystem** objects. The first **CoordSystem** object is the
object on which the **IsEssentiallyIdentical** method is invoked. The
second **CoordSystem** object is supplied as an argument.

The result of the comparison is a returned Boolean value. If this value
is **True**, the **CoordSystem** objects are essentially identical. If
this value is **False**, the **CoordSystem** objects differ. Essentially
identical is defined to mean that storage coordinates based on the two
coordinate systems would reference identically. Thus characteristics
such as base storage type, storage resolution and data center, geodetic
datum, vertical datum, projection algorithm, and projection algorithm
parameters are considered in this comparison, while other
characteristics such as Name, Description, paper scale, GUID, GUIDType,
and I/O units and formatting are not considered.

### Syntax

object.**IsEssentiallyIdentical(*pCoordSystem,
pIsEssentiallyIdentical*)**

### Elements

**object**

Required. The **CoordSystem** object.

**pCoordSystem**

***I/O:*** Input ***R/O:*** Required ***DataType:*** CoordSystem Object\
***Description:*** The **CoordSystem** object with which to compare.

**pIsEssentiallyIdentical**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Returns a **True** value if the coordinate systems
are essentially identical. Otherwise, this argument returns a **False**
value.

### Remarks
