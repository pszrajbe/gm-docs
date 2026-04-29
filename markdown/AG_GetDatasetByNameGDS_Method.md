# GetDatasetByName Method

### Description

The **GetDatasetByName** method is used to obtain a **GeocodingDataset**
object from the directory, given the name of the dataset passed as a
parameter.

### Syntax

object.**GetDatasetByName(*DatasetName*)**

### Elements

**object**

Required. The **GeocodingDirectoryService** object.

**DatasetName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The name of the dataset

### Return Value

***DataType***: **GeocodingDataset** object\
***Description***: The object that is returned from the directory.

### Remarks

The **LoadDirectory** method must be called before this method is
invoked; otherwise, a trappable error is raised.
