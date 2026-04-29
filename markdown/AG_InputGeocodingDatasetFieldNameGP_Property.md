# InputGeocodingDatasetFieldName Property

### Description

The **InputGeocodingDatasetFieldName** property is used when the
**GeocodingDatasetMode** property is set to *gmgcpVariableDataset* in
order to define the field on the input recordset to be used to determine
the geocoding dataset on a per-record basis.

### Syntax

object.**InputGeocodingDatasetFieldName**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write String

### Remarks

Required if **GeocodingDatasetMode** is set to *gmgcpVariableDataset*;
otherwise it is ignored. The values from the field must match the name
of a geocoding dataset found in the geocoding directory specified by the
**GeocodingDirectory** property.

If provided, it must match the name of a field in the **InputRecordset**
that contains values that map to geocoding dataset names found in the
**GeocodingDirectory**.

Records in the input recordset that contain values that do not match
entries in the geocoding directory, or which refer to elements that have
invalid values, will be assigned a failure status in the output
recordset, and no geocode processing will take place for that record.

Examples of the use of this property could be as follows:

- In the United States: a STATENAME field that contains standard
  two-letter postal abbreviations (e.g., \"AL\" = Alabama) used to look
  up a state-specific address geocoding index (AGI) for the case in
  which the geocoding dataset is tiled by state.
- In Europe: a COUNTRY field that contains the names of countries (e.g.,
  Italia) used to look up a country-specific geocoding engine and AGI
  for the case in which geocoding rules (and data) vary by country.
