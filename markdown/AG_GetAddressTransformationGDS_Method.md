# GetAddressTransformation Method

### Description

The **GetAddressTransformation** method is used to obtain the correct
**AddressTransformation** object, given the name of the dataset and the
address definition object selected.

### Syntax

object.**GetAddressTransformation(*DatasetName, SelectedDefinition*)**

### Elements

**object**

Required. The **GeocodingDirectoryService** object.

**DatasetName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The name of the dataset.

**SelectedDefinition**

***I/O***: Input ***R/O***: Required ***DataType***:
**AddressDefinition**\
***Description***: The address definition object that is selected.

### Return Value

***DataType***: **AddressTransformation** object\
***Description***: The object that is returned.

### Remarks

The **LoadDirectory** method must be called before this method is
invoked; otherwise, a trappable error is raised.
