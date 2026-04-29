# FindAllSnapPoints Method

### Description

The **FindAllSnapPoints** method analyzes vector data and retrieves all
points on the geometry/located object that are within snap tolerance
from a point specified by the user.

### Syntax

object.**FindAllSnapPoints(*LocatedObject, InputPoint, ParentGeometry,
SnapGeometries, SnapPoints, SnapTypes, SnapDistances, KeyPointIndices,
KeyPointTotalIndices*)**

### Elements

**object**

Required. The **SnapService** object.

**LocatedObject**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description***: Input located object containing geometry to which to
snap.

**InputPoint**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point\
***Description***: Input point from which to search for snap points on
the geometry contained in the input located object.

**ParentGeometry**

***I/O***: Output ***R/O:*** Required ***DataType:*** Object\
***Description***: The geometry contained within the located object.

**SnapGeometries**

***I/O***: Input ***R/O:*** Required ***DataType:*** GeometryCollection\
***Description***: An array of geometries to which the *inputPoint* was
snapped. If the input geometry contained in the *LocatedObject* is one
of the geometry types that consists of multiple subgeometries, such as a
boundary geometry which can contain multiple holes, then each geometry
contained in the *snapGeometries* collection will be the subgeometry to
which the input point was snapped.

**SnapPoints**

***I/O***: Input ***R/O:*** Required ***DataType:*** Points\
***Description***: An array of projected points onto the
*SnapGeometries*.

**SnapTypes**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description***: An array of types of snaps that were found.

[![](list.gif){border="0" width="12"
height="11"}](WH_untitled00000201.htm) Select to display values for this
argument.

**SnapDistances**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description***: An array of distances from the inputPoint to its
corresponding snap point in the *snapPoints* array.

**KeyPointIndices**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description***: An array of indices, each of which is the index value
as it is related to the corresponding snap geometry, of the previous
vertex of the segment to which its corresponding snap point snapped.
When the input geometry is not a type that can contain multiple
subgeometries, then these values are the same as the
*keyPointTotalIndices*. When the input geometry is a type that can
contain subgeometries, for example a boundary geometry, then these
values would be the indices as they relate to the subgeometries to which
the point was snapped.

**KeyPointTotlalIndices**

***I/O***: Input ***R/O:*** ***DataType:*** Variant\
***Description***: An array of indices, each of which is the index
value, as it is related to the geometry contained in the locate object,
of the previous vertex of the segment to which its corresponding snap
point snapped.

### Return Value

***DataType***: Boolean

### Remarks

The *LocatedObject* argument must be of type *GeometryObject* for this
method to work. If it is not an exception is thrown. The output values
are parallel arrays such that information in location j of all arrays
are related.

Constants with values greater than 1000 imply the associated return
point cannot be removed from the geometry.
