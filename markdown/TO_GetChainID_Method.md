# GetChainID Method

### Description

The **GetChainID** method returns the ID of a chain that constitutes the
feature, given its index on this feature.

### Syntax

object.**GetChainID(*index*)**

### Elements

**object**

Required. The **TopoFeature** object.

**index**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: A sequential chain index for the feature, falling
between 1 and **TopoFeature.ChainCount**.

### Return Value

***DataType***: long\
***Description:*** The ID of the specified chain within the
**TopoFeature**.

### Remarks
