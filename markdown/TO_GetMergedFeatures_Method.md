# GetMergedFeatures Method

### Description

The **GetMergedFeatures** method finds unions of features and returns
them as a **SpatialUnions** object. If two features touch each other,
they will be placed in the same union. The output **SpatialUnions**
object contains merged geometry of features (separately for each union).

### Syntax

object.**GetMergedFeatures(*group_ind, tolerance, max_num_iterations,
num_iterations, num_test_iterations*)**

### Elements

**object**

Required. The **TopoFactory** object.

**group_ind**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: Provides the index of the group for which unions are
to be determined.

**tolerance**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** double\
***Description:*** An absolute tolerance to determine whether geometries
are intersecting.

**max_num_iterations**

***I/O:*** Input ***R/O***: **** Required ***DataType***: **** long\
***Description:*** A maximum number of iterations to perform. If the
method doesn\'t succeed for *max_num_interations*, the method returns an
error. The recommended value is 20.

**num_iterations**

***I/O:*** Output ***R/O***: **** Required ***DataType***: **** long\
***Description:*** The value of this output parameter determines how
many iterations that found some intersections have been done.

**num_test_iterations**

***I/O:*** Output ***R/O***: **** Required ***DataType***: **** long\
***Description:*** The value of this output parameter determines how
many iterations that didn\'t find any intersections have been done. Its
value may be only 0 or 1.

### Return Value

***DataType***: **SpatialUnions**\*\
***Description:*** On output, this parameter contains the
**SpatialUnions** object. If no unions are found, this parameter is set
to NULL instead of returning the empty object.

### Remarks

This method is significantly more efficient than the combination of
TopoFactory::Build + TopoSystem::GetSpatialUnions(,gmtpspopTouches),
since it tries to avoid calculating and storing the interior
intersections that don\'t take part in forming the merged geometry.
