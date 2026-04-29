# GetNodeID Method

### Description

The **GetNodeID** method returns the ID of a node associated with this
feature, given its index on this feature.

### Syntax

object.**GetNodeID(*index*)**

### Elements

**object**

Required. The **TopoFeature** object.

**index**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: A sequential node index for the feature, falling
between 1 and **TopoFeature.NodeCount.**

### Return Value

***DataType***: long

***Description:*** The ID of the specified node within the
**TopoSystem**.

### Remarks
