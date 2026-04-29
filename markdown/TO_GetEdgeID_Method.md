# GetEdgeID Method

### Description

The **GetEdgeID** method returns the ID of an edge associated with this
feature, given its index on this feature.

### Syntax

object.**GetEdgeID(*index*)**

### Elements

**object**

Required. The **TopoFeature** object.

**index**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: A sequential edge index for the feature, falling
between 1 and **TopoFeature.EdgeCount**.

### Return Value

***DataType***: long\
***Description:*** The ID of the specified edge within the
**TopoSystem**.

### Remarks
