# GeocodingDirectoryService Property

### Description

The **GeocodingDirectoryService** property provides runtime access to an
instance of this service object that has been created by the pipe and
which has been loaded with the geocoding directory specified in the
**GeocodingDirectory** property.

### Syntax

object.**GeocodingDirectoryService**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Only **GeocodingDirectoryService**

### Remarks

This service object provides read-only access to the
**GeocodingDataset** objects and address definition information found in
the geocoding directory file.

It is not populated until the **GeocodingDirectory** property has been
set.
