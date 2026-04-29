# SIMPLIFY

### Description

**SIMPLIFY** returns the simplified geometry. The simplification
algorithm is based on the classical Douglas-Poiker algorithm, with
further adaptation to honor critical Z values, to avoid creation of
self-intersections, and to adopt special provisions for closed loops.
This is a scalar function.

### Syntax

SIMPLIFY(Geometry, Distance, ZDistance)

### Elements

**Geometry**

***I/O***: Input ***R/O***: Required ***DataType***:\
***Description***: The geometry to be simplified. The type of the input
geometry can be *gdbLinear*, *gdbAreal* or *gdbAnySpatial*.

**Distance**

***I/O***: Input ***R/O***: Required ***DataType***:\
***Description***: The maximal distance in meters in the x-y plane
between the original geometry and the simplified geometry. This
parameter is optional. If missing, 100 is the default.

**ZDistance**

***I/O***: Input ***R/O***: Optional ***DataType***:\
***Description***: The maximal elevation distance allowed between a
vertex on the original line and the simplified line. The *ZDistance* is
used to determine if the vertex should be kept based on its significance
in the elevation profile. If the *ZDistance* is negative, the elevation
values are ignored. This parameter is optional. If missing, -1 is the
default.

### Return Type

Is the same as input geometry.

### Remarks

If the geometry is a collection, each sub geometry is simplified
separately. For gdbSpatial geometries, only linear and areal components
are simplified.

If the geometry is not defined (NULL value), the NULL value is returned.

If the geometry contains an arc, the arc is returned unchanged.
