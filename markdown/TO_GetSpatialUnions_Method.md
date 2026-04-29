# GetSpatialUnions Method

### Description

The **GetSpatialUnions** method finds all unions (sets of spatially
related features to be merged) whose topology satisfies a given spatial
operator and returns them as a **SpatialUnions** object.

### Syntax

object.**GetSpatialUnions(*group_ind, merge_condition*)**

### Elements

**object**

Required. The **TopoSystem** object.

**group_ind**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: Provides the index of the group for which unions are
to be determined.

**merge_condition**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** long\
***Description:*** Provides the spatial relationship condition which
must be satisfied for two features to be merged into the same union.
Note that some operators return identical results -- e.g.,
*gmtpspopContains* and *gmtpspopContainedBy*. Unions are determined by
the minimal equivalence relation containing the spatial operator. See
the [Topology Spatial Operator Constants](TO_untitled00000033.htm) for
predefined values which can be used for this parameter.

### Return Value

***DataType***: **SpatialUnions**\*\
***Description:*** On output, this parameter contains the
[**SpatialUnions**](TO_SpatialUnions_Object.htm) object. If no unions
are found, this parameter is set to NULL instead of returning an empty
object.

### Remarks
