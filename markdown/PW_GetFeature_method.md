# GetFeature Method

### Description

The **GetFeature** method returns an object that models one real world
object called a feature. At the point of creation, the feature is bound
to the supplied selection, and it is bound to the current row in the
selection. If the selection is not on a valid row, the feature will be
in an uninitialized state. If the feature is uninitialized, the
programmer should initialize the feature returned from this method by
setting its **Keys** or **Bookmark** property. (Note that finding the
key could be expensive, so work with bookmarks where possible.)

### Syntax

object.**GetFeature(*objSelection*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**objSelection**

***I/O***: Input ***R/O***: Required ***DataType***: **GRecordset**\
***Description***: Data selection recordset or Nothing for the entire
feature class.

### Return Value

***DataType***: **GFeature**\
***Description***: Output feature.

### Remarks
