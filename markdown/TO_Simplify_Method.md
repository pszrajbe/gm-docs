# Simplify Method

### Description

The **Simplify** method applies topology preserving simplification to
polylines that represent the topo edges. Arcs are unaffected. The
simplified geometry is accessed through the **TopoFeature::GeometryBlob,
TopoEdge::GeometryBlob, TopoRing::GeometryBlob,** and
**TopoFace::GeometryBlob** properties.

The simplification algorithm is based on a topology preserving
modification of the classical Douglas-Poiker algorithm, with further
adaptation to honor critical Z values.

### Syntax

object.**Simplify(*xy_tolerance, z_tolerance*)**

### Elements

**object**

Required. The **TopoSystem** object.

**xy_tolerance**

***I/O:*** Input ***R/O***: Required ***DataType***: VARIANT\
***Description***: Determines the maximal distance in the x-y plane
between the original polyline and the simplified polyline. If it is a
single value of type double, it represents a tolerance to be applied to
all groups. If it is an array of double values that match in number the
number of groups in the **TopoSystem**, the values are interpreted as
individual tolerance values for the input groups. Any other type of
input is invalid. A zero tolerance value means that no simplification
should be applied for edges shared by features from the corresponding
input group.

**z_tolerance**

***I/O:*** Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***: Determines whether a point should be retained on
grounds of its significance in the elevation profile, regardless of its
suitability for retention based on the *xy_tolerance* parameter. If not
provided or null, Z is disregarded and simplification proceeds based
solely on the location of each point in the XY plane, and the
*xy_tolerance* parameter. If provided, *z_tolerance* represents the
maximum allowed difference in elevation between a point on the original
line and a baseline (simplified line). Specifically, it defines a
threshold as to whether the elevation of a vertex deviates from the
current baseline by more than the specified amount. If it is a single
value of type double, it represents a tolerance to be applied to all
groups. If it is an array of double values that match in number the
number of groups in the **TopoSystem**, the values are interpreted as
individual tolerance values for the input groups. Any other type of
input is invalid.

### Remarks

Edges that are shared by features from more than one group are
simplified with the minimal tolerance of all tolerances defined for the
groups to which the edge belongs.
