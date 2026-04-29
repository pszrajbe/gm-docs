# LeastSquares Property

### Description

The **LeastSquares** property points to a **LeastSquares** object. This
object transforms the coordinates from tablet coordinates to another
coordinate system, as required (normally to the GeoWorkspace world
coordinates).

### Syntax

object.**LeastSquares**

### Elements

**object**

Required. The **GMDigitizingTabletInterface** object.

### DataType

Read-Write Object

### Remarks

The property's default value is NULL. If NULL, no transformation of
input coordinates occurs.
