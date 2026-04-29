# Build Method

### Description

The **Build** method computes all intersections between input
geometries. It treats as intersecting any two segments or points that
are within tolerance and automatically inserts intersection points. It
generates a **TopoSystem** object as its output.

### Syntax

object.**Build(*tolerance, max_num_iterations, num_iterations,
num_test_iterations*)**

### Elements

**object**

Required. The **TopoFactory** object.

**tolerance**

***I/O***: Input ***R/O***: Required ***DataType***: double\
***Description***: An absolute tolerance to determine whether geometries
are intersecting.

**max_num_iterations**

***I/O***: **** Input ***R/O***: **** Required ***DataType***: long\
***Description***: A maximum number of iterations to perform. The
recommended value is 20.

**num_iterations**

***I/O***: **** Output ***R/O***: **** Required ***DataType***: long\
***Description***: This value determines how many iterations that found
some intersections have been done. The value equal to
max_num_iterations+1 is output if the method is unable to resolve all
intersections for *max_num_iterations*. Fortunately, some of the
intersections (for example, a vertex that is too close to a line
segment) do not prevent construction of a valid **TopoSystem** object.
But if 100% cleanness is important, the output value of the parameter
must be checked.

**num_test_iterations**

***I/O***: **** Output ***R/O***: **** Required ***DataType***: long\
***Description***: This value reports how many iterations that didn't
find any intersections have been done. (Its value may be only 0 or 1.)

### Return Value

***DataType***: **TopoSystem**\*\
***Description:*** It is equal to NULL (*Nothing* in VB) if the method
does not resolve all intersections for *max_num_iterations* and it
prevents the construction of a valid topology structure; otherwise, it
is a pointer to the **TopoSystem** object that contains all topological
primitives formed by the input geometries and the relations between
them.

### Remarks

Geometry must have already been added to the **TopoFactory** before
calling this method. All groups and features must be complete (i.e.,
each "Begin" call must be matched by a corresponding "End" call). This
process is iterative because the insertion of intersection points may
cause other intersections to form.

The **ClearAll** method must be called after the **Build** method is
called, if the **TopoFactory** is to be used in the generation of any
further **TopoSystem** objects.
