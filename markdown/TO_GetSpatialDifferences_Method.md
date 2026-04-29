# GetSpatialDifferences Method

### Description

The **GetSpatialDifferences** method finds all primitives (edges, faces,
and nodes) that are not parts of the identified mask group and returns
them as a **SpatialDifferences** object.

### Syntax

object.**GetSpatialDifferences(*mask_group_ind*)**

### Elements

**object**

Required. The **TopoSystem** object.

**mask_group_ind**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: Provides the index of the group which is to serve as
the mask for the spatial difference.

### Return Value

***DataType***: **SpatialDifferences**\*\
***Description:*** See
[**SpatialDifferences**](TO_SpatialDifferences_Object.htm) Object.

### Remarks
