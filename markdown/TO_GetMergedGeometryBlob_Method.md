# GetMergedGeometryBlob Method

### Description

The **GetMergedGeometryBlob** method returns a geometry blob
representing the merging of all input features into a single feature.
The resulting geometry will likely be a geometry collection.

### Syntax

object.**GetMergedGeometryBlob(*tolerance, max_num_iterations,
num_iterations, num_test_iterations*)**

### Elements

**object**

Required. The **TopoFactory** object.

**tolerance**

***I/O:*** Input ***R/O***: Required ***DataType***: double\
***Description***: An absolute tolerance to determine whether geometries
are intersecting.

**max_num_iterations**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** long\
***Description:*** A maximum number of iterations to do. If this method
doesn't succeed for *max_num_iterations*, then the output value of the
parameter *result* is equal to false (\*result ==VARIANT_FALSE).
Recommended value is 20.

**num_iterations**

***I/O:*** Output ***R/O***: **** Required ***DataType***: **** long\
***Description:*** This value reports how many iterations that found
some intersections have been done.

**num_test_iterations**

***I/O:*** Output ***R/O***: **** Required ***DataType***: **** long\
***Description:*** This value reports how many iterations that didn't
find any intersections have been done. (Its value may be only 0 or 1.)

### Return Value

***DataType***: VARIANT\
***Description:*** This value is of *GDO geometry blob* format

### Remarks

This method merges faces which are adjacent and joins edges connected by
nodes of degree 2, returning a geometry blob. The topology is not
edited; the merging occurs only within the output geometry blob. This
method dissolves all internal topological primitives. Specifically, edge
and nodes internal to faces, and nodes internal to edges, will not
appear in the output geometies.

This method may return an empty VARIANT if no geometries have been
input, if no input geometries have satisfied the group box filter,
and/or if no input geometries exceed the provided tolerance.

All groups and features must be complete (i.e., each "Begin" call must
be matched by a corresponding "End" call).
