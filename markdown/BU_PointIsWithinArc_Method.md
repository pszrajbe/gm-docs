# PointIsWithinArc Method

### Description

The **PointIsWithinArc** method determines whether a given point is
within the sweep of an arc given the start point, end point, and the
normal that defines the plane of the arc. The point being tested does
not actually have to lie on the arc itself, but if it is within the
sweep of the arc, this function returns a **True** value.

### Syntax

module.**PointIsWithinArc(*start, end, normal, testPoint*)**

### Elements

**module**

The **BasicMath** module.

**start**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The start point of the arc.

**end**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The end point of the arc.

**normal**

***I/O***: Input ***R/O:*** Required ***DataType:*** Vector object\
***Description***: The normal unit vector which defines the plane of the
arc.

**testPoint**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The point being tested to see if it is within the
arc.

### Return Value

***DataType***: Boolean

### Remarks

The normal unit vector which defines the plane of the arc also defines
the sweep direction of the arc using the right hand rule. The arc will
sweep in the direction of the curl of the fingers when the thumb points
in the direction of the normal.
