# GetFeature Method

### Description

The **GetFeature** method returns the **TopoFeature** associated with a
given ID.

### Syntax

object.**GetFeature(*feature_id*)**

### Elements

**object**

Required. The **TopoSystem** object.

**feature_id**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: The *feature_id* must be in the range from 1 to the
value that is returned by the **FeatureCount** property.

### Return Value

***DataType***: **TopoFeature**\*\
***Description:*** See [**TopoFeature**](TO_TopoFeature_Object.htm)
Object.

### Remarks
