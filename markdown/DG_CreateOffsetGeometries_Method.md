# CreateOffsetGeometries Method

### Description

The **CreateOffsetGeometries** method is used to create two geometries
which mimic the shape of the *Inputgeometry* but is offset by a distance
defined by *OffsetDistance*. The *RightGeometry* and *LeftGeometry*
parameters return the offset geometries where right or left is defined
by the direction of the points of the *InputGeometry*.

### Syntax

CreateOffsetGeometries**(*InputGeometry, OffsetDistance, RightGeometry,
LeftGeometry*)**

### Elements

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***:

**OffsetDistance**

***I/O***: Input ***R/O***: Required ***DataType***: double\
***Description***:

**RightGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***:

**LeftGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***:

### Remarks

The *InputGeometry* parameter for CreateOffsetGeometries must be either
a LineGeometry, PolylineGeometry, or PolygonGeometry. The return
geometries will be either PolylineGeometries or PolygonGeometries.
