# CopyGeometryParallel Method

### Description

The **CopyGeometryParallel** method is used to create a geometry which
mimics the shape of the *Inputgeometry* but is offset by a distance
defined by *OffsetDistance*. The *InputPoint* is used to determine which
side of the *InputGeometry* to create the *OffsetGeometry*.

### Syntax

CopyGeometryParallel**(*InputGeometry, InputPoint, OffsetDistance,
OffsetGeometry*)**

### Elements

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***:

**InputPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***:

**OffsetDistance**

***I/O***: Input ***R/O***: Required ***DataType***: double\
***Description***:

**OffsetGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***:

### Remarks

The *InputGeometry* parameter for CopyGeometryParallel must be either a
LineGeometry, PolylineGeometry, or PolygonGeometry. The return geometry
will be either a PolylineGeometry or a PolygonGeometry.
