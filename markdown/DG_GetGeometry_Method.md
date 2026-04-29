# GetGeometry Method

### Description

The **GetGeometry** method returns the geometry in its current state of
digitization. This method is similar to the **EndGeometry** method but
it does not reset the state of the service. This method can only be
called between a **BeginGeometry** and **EndGeometry**. It can be called
as often as needed.

### Syntax

object.**GetGeometry(*Geometry, CurrentOnly*)**

### Elements

**object**

Required. The **GeometryPlacementService** object.

**Geometry**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** See the description for the *CurrentOnly* argument,
below.

**CurrentOnly**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Boolean\
***Description:*** If this argument is True, this method returns the
geometry currently in dynamics. If it is False, this method returns the
entire geometry, including previously placed geometrires of a
collection. The default value is True, meaning that the current behavior
is maintained.

### Return Value

***DataType:*** Long\
***Description:***

### Remarks
