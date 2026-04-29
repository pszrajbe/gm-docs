# DatasetNames Property

### Description

The **DatasetNames** property is used to obtain an array of all the
names used to identify the geocoding datasets that are available within
the **GeocodingDirectory**.

### Syntax

object.**DatasetNames**

### Elements

**object**

Required. The **GeocodingDirectoryService** object.

### DataType

Read-Only Array of Strings

### Remarks

The **LoadDirectory** method must be called before this method is
invoked; otherwise, a trappable error is raised.
