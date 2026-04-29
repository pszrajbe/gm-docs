# BeginInputFeature Method

### Description

The **BeginInputFeature** method along with **EndInputFeature** are used
to delimit the input geometries belonging to the same feature.

### Syntax

object.**BeginInputFeature()**

### Elements

**object**

Required. The **TopoFactory** object.

### Return Value

***DataType***: long\
***Description:*** This method returns a unique identifier for each
feature. This ID is unique across all groups. The first feature has the
identifier 1, the second 2, etc.

### Remarks

This method may not be called without a previous call to
**BeginInputGroup**. This method throws an error if there is another
feature already "in progress" (i.e., if **BeginInputFeature** has been
previously called without a corresponding **EndInputFeature**).
