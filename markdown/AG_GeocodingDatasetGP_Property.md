# GeocodingDataset Property

### Description

The **GeocodingDataset** property is used when the
**GeocodingDatasetMode** property is set to *gmgcpSingleDataset* in
order to define the name of the geocoding dataset to be used in
geocoding.

### Syntax

object.**GeocodingDataset**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write String

### Remarks

Required if **GeocodingDatasetMode** is set to *gmgcpSingleDataset*; it
is ignored otherwise.

The specified value must match the name of a geocoding dataset found in
the geocoding directory specified by the **GeocodingDirectory**
property.
