# GetFeatureID Method

### Description

The **GetFeatureID** method returns the ID of a feature associated with
this edge, node, or face object, given its index on this edge, node, or
face object, respectively.

### Syntax

object.**GetFeatureID(*index*)**

### Elements

**object**

Required. The **TopoEdge**, **TopoNode,** or **TopoFace** object.

**index**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: A sequential feature index for the edge, node, or
face object, falling between 1 and *FeatureCount*.

### Return Value

***DataType***: long\
***Description:***

### Remarks

The ID of the specified feature within the **TopoSystem**.
