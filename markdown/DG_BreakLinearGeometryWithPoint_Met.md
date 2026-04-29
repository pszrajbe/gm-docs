# BreakLinearGeometryWithPoint Method

### Description

The **BreakLinearGeometryWithPoint** method creates two geometries by
breaking an existing geometry at a specified point. Typically, this
method is used in commands to enable breaks in linework during
digitization. This maintains intersection nodes.

### Syntax

BreakLinearGeometryWithPoint**(*InputGeometry, BreakPoint, outputGeom1,
outputGeom2*)**

### Elements

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The geometry to break. Valid input geometries are
lines, polylines, composite polylines and arcs.

**BreakPoint**

***I/O***: Input ***R/O***: Required ***DataType***: **Point** object\
***Description***: The point at which the break is to occur.

**outputGeom1**

***I/O***: Output ***R/O***: Required ***DataType***:\
***Description***: The first geometry created by breaking the input
geometry. This geometry extends from the start of the input geometry up
to and including the break point.

**outputGeom2**

***I/O***: Output ***R/O***: Required ***DataType***:\
***Description***: The second geometry created by breaking the input
geometry. This geometry extends from the break point up to and including
the end of the input geometry.

### Remarks

The **Point** object specified by the *BreakPoint* argument has to be on
the input geometry for it to be valid. If the break point coincides with
the start point of the input geometry, the *outputGeom1* argument is
null. If it coincides with the endpoint of the input geometry, the
*outputgeom2* argument is null.
