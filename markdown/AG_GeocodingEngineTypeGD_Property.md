# GeocodingEngineType Property

### Description

The **GeocodingEngineType** property is used to return the ProgID of the
(forward) geocoding engine so that an instance of the geocoding engine
can be instantiated.

### Syntax

object.**GeocodingEngineType**

### Elements

**object**

Required. The **GeocodingDataset** object.

### DataType

Read-Only String

### Remarks

The object identified by the ProgID will implement the
**IGMGeocodingEngine** interface.

This property will return a NULL string if the dataset does not support
a geocoding engine.
