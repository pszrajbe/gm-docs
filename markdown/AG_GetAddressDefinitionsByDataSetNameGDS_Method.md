# GetAddressDefinitionsByDatasetName Method

### Description

The **GetAddressDefinitionsByDatasetName** method is used to obtain all
of the **AddressDefinition** objects that the named **GeocodingDataset**
supports for geocoding operations.

### Syntax

object.**GetAddressDefinitionsByDatasetName(*DatasetName*)**

### Elements

**object**

Required. The **GeocodingDirectoryService** object.

**DatasetName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The specified **GeocodingDataset** for which you want
to obtain all of the **AddressDefinition** objects that it supports for
geocoding operations.

### Return Value

***DataType***: **GMCollection** of **AddressDefinitions** objects\
***Description***: The **AddressDefinition** objects that the named
**GeocodingDataset** supports for geocoding operations.

### Remarks

The **LoadDirectory** method must be called before this method is
invoked; otherwise, a trappable error is raised.
