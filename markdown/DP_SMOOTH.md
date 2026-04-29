# SMOOTH

### Description

**SMOOTH** returns the smoothed geometry. The smoothing algorithm is
based on the weighted-average smoothing algorithm. For closed loops, the
set of lookahead points "wraps" around to points on the other end of the
polyline/polygon. This is a scalar function.

### Syntax

SMOOTH(Geometry, LookAhead, Weight, DensificationTolerance)

### Elements

**Geometry**

***I/O***: Input ***R/O***: Required ***DataType***:\
***Description***: The geometry to be smoothed. The type of the input
geometry can be *gdbLinear*, *gdbAreal* or *gdbAnySpatial*.

**LookAhead**

***I/O***: Input ***R/O***: Optional ***DataType***:\
***Description***: A number-of-vertices value. It specifies how many
vertices ahead of and behind the vertex to be smoothed influence the
smooth of that vertex. For example, for a linear geometry with n
vertices, and a look-ahead value of 3, when the weighted average
algorithm looks at vertices 2 through n-1, it also looks at the 3 (if
possible) vertices before and after each of those vertices. If the
densification tolerance is greater than zero, there may have been
additional vertices temporarily added to the line geometry. *LookAhead*
is an integer value greater than or equal to 1. This parameter is
optional. If missing, 3 is the default.

**Weight**

***I/O***: Input ***R/O***: Optional ***DataType***:\
***Description***: A numeric factor that specifies how weights are
assigned to neighboring vertices during the averaging process. Weight is
a number greater than or equal to 0.0 and less than or equal to 1.0. If
the value is 0.0, there is no smoothing, and as the value increases,
more smoothing occurs. This parameter is optional. If missing, 0.5 is
the default.

**Densification tolerance**

***I/O***: Input ***R/O***: Optional ***DataType***:\
***Description***: A distance in meters. It determines how many vertices
are temporarily added along the geometry in order to replace the
original vertices. The temporary vertices are deleted once the smoothing
process is completed. Densification tolerance is greater than or equal
to 0. If the densification tolerance is 0, no vertices are added. This
parameter is optional. If missing, 0 is the default.

### Return Type

Is the same as input geometry.

### Remarks

If the geometry is a collection, each sub geometry is smoothed
separately. For gdbAnySpatial geometries, only linear and areal
components are smoothed.

If the geometry is not defined (NULL value), the NULL value is returned.

If the geometry contains an arc, the arc is returned unchanged.
