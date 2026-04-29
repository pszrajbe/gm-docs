# GeocodingDatasetMode Property

### Description

The **GeocodingDatasetMode** property provides a means to set and to get
the manner in which the geocoding directory is to be used.

### Syntax

object.**GeocodingDatasetMode**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write Long (enum)

### Remarks

The possible values for this mode are as follows:

- *gmgcpSingleDataset* - 1
- *gmgcpVariableDataset* - 2

If set to *gmgcpSingleDataset*, the **GeocodingDataset** property must
be set, and the **InputGeocodingDatasetFieldName** property is ignored.

If set to *gmgcpVariableDataset*, the **InputGeocodingDataFieldName**
property must be set, and the **GeocodingDataset** property is ignored.
