# SnapToLocatedObject Method

### Description

The **SnapToLocatedObject** method analyzes raster and vector data and
snaps to the point on a located object closest to a user specified point
and within a tolerance specified by the user. This method is similar to
the **SnapToGeometry** method except that the function takes a located
object instead of an input geometry.

### Syntax

object.**SnapToLocatedObject(*LocatedObject, inputPoint, ParentGeometry,
snapGeometry, snapPoint, snapType, snapDistance, keyPointIndex,
keyPointTotalIndex\[, snapLine\]*)**

### Elements

**object**

Required. The **AdvancedSnapService** object.

**LocatedObject**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description***: Input located object containing geometry to which to
snap.

**inputPoint**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point\
***Description***: Input point used snap to inputGeomery.

**ParentGeometry**

***I/O***: Output ***R/O:*** Required ***DataType:*** Point\
***Description***: The geometry contained within the located object.

**snapGeometry**

***I/O***: Output ***R/O:*** Required ***DataType:*** Object\
***Description***: Geometry to which the *inputPoint* was snapped. If
the input geometry contained in the *LocatedObject* is one of the
geometry types that consist of multiple subgeometries, such as a
boundary geometry, the *snapGeometry* will be the subgeometry to which
the input point was snapped.

***snapPoint***

***I/O***: Output ***R/O:*** Required ***DataType:*** Point\
***Description***: Projected point onto the *SnapGeometry*.

**snapType**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: The type of point to which was snapped.

[![](list.gif){border="0" width="12"
height="11"}](DG_untitled00000034.htm) Select to display values for this
argument.

**snapDistance**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description***: The distance from the *inputPoint* to the
*snapPoint*.

**keyPointIndex**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: The index value (as related to the snapped geometry)
of the vertex that is previous to the snapped point. When the input
geometry on which the snap is being performed is not a type that can
contain multiple subgeometries, then this value is the same as the
*keyPointTotalIndex*. When the input geometry is a type that can contain
subgeometries, for example a boundary geometry, then this value would be
the index as it relates to the subgeometry to which the point was
snapped.

**keyPointTotalIndex**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: The index value, as it is related to the geometry
contained in the located object, of the vertex that is previous to the
snapped point.

**snapLine**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description***: Geometry to which the *inputPoint* was snapped
parallel. This parameter will only contain a value if the return
*snapType* value is either *gmssOnParallel* or *gmssOnElementParallel*.

### Return Value

***DataType***: Boolean

### Remarks

The *LocatedObject* argument must be of type *Raster Geometry* or
*GeometryObject* for this method to work. If it is not, an exception is
thrown.

Constants with values greater than 1000 imply the associated return
point cannot be removed from the geometry. The exception to this rule is
if the geometry is a sub geometry in a **GeometryCollection** object or
hole in a **BoundaryGeometry** object. The *snapLine* parameter is an
optional parameter. Before a *snapLine* geometry can be returned, a
geometry must be set on the ParallelGeometry property and a point must
be set on the AnchorPoint property.
