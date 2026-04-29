# ReverseGeocodingEngineType Property

### Description

The **ReverseGeocodingEngineType** property is used to return the ProgID
of the reverse geocoding engine so that an instance of the reverse
geocoding engine can be instantiated.

### Syntax

object.**ReverseGeocodingEngineType**

### Elements

**object**

Required. The **GeocodingDataset** object.

### DataType

Read-Only String

### Remarks

The object identified by the ProgID will implement the
**IGMReverseGeocodingEngine** interface.

This property will return a NULL string if the dataset does not support
a **ReverseGeocodingEngine**.
