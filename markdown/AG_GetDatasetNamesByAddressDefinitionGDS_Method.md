# GetDatasetNamesByAddressDefinition Method

### Description

The **GetDatasetNamesByAddressDefinition** method is used to obtain an
array of strings that contain the name of the datasets that can support
geocoding via a particular **AddressDefinition** object.

### Syntax

object.**GetDatasetNamesByAddressDefinition(*AddressDefinition*)**

### Elements

**object**

Required. The **GeocodingDirectoryService** object.

**AddressDefinition**

***I/O***: Input ***R/O***: Required ***DataType***:
**AddressDefinition**\
***Description***: The **AddressDefinition** object.

### Return Value

***DataType***: Array of Strings\
***Description***: Contains the names of the datasets that can support
geocoding via the object specified by the input parameter.

### Remarks

The **LoadDirectory** method must be called before this method is
invoked; otherwise, a trappable error is raised.
