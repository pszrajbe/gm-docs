# Smooth Method

### Description

The **Smooth** method applies topology preserving smoothing to polylines
representing the topo edges. Arcs are unaffected. The smoothed geometry
is accessed through the **TopoFeature::GeometryBlob**,
**TopoEdge::GeometryBlob**, **TopoRing::GeometryBlob**, and
**TopoFace::GeometryBlob** properties.

The smoothing algorithm is based on a topology-preserving modification
of the weighted-average smoothing algorithm.

### Syntax

object.**Smooth(*lookahead_point_count, attenuation_factor,
densification_tolerance*)**

### Elements

**object**

Required. The **TopoSystem** object.

**lookahead_point_count**

***I/O:*** Input ***R/O***: Required ***DataType***: VARIANT\
***Description***: Specifies how many points ahead of and behind the
point to be smoothed influence the smoothing of that point. For closed
edges, the set of lookahead points "wraps" around to points on the other
end of the edge. The parameter's value can be either a single value of
type long, or an array of long values. A single value indicates that the
parameter is common for all groups. It should be greater than or equal
to 1. If it is an array of long values that match in number the number
of groups in the **TopoSystem**, the values are interpreted as
individual values for the input groups. Every value should be greater
than or equal to 0. The zero value indicates that no smoothing will
occur. Any other type of input is invalid.

**attenuation_factor**

***I/O:*** Input ***R/O***: Required ***DataType***: VARIANT\
***Description***: Specifies how weights are assigned to neighboring
points during averaging. The parameter's value can be either a single
value of type double, or an array of double values. A single value
indicates that the parameter is common for all groups. It should be
between 0.0 and 1.0. If it is an array of double values that match in
number the number of groups in the **TopoSystem**, the values are
interpreted as individual values for the input groups. Every value
should be between 0.0 and 1.0. Any other type of input is invalid.

**densification_tolerance**

***I/O:*** Input ***R/O***: Required ***DataType***: VARIANT\
***Description***: Specifies the maximum distance between points on the
feature before the smoothing process. Artificial points are inserted
within the input geometry to keep the maximal distance between the
points within the tolerance. These artificial points do not appear in
the result. The parameter's value can be either a single value of type
double, or an array of double values. A single value indicates that the
parameter is common for all groups. It should be greater than or equal
to zero. A zero value means that no artificial points are inserted
before smoothing. If it is an array of double values that match in
number the number of groups in the **TopoSystem**, the values are
interpreted as individual values for the input groups. It should be
greater than or equal to zero. A zero value means that no artificial
points are inserted before smoothing. Any other type of input is
invalid.

### Remarks

Edges that are shared by features from more than one group are smoothed
with parameters defined for the minimal group index to which the edge
belongs.
