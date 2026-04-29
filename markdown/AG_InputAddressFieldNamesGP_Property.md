# InputAddressFieldNames Property

### Description

The **InputAddressFieldNames** property is used to assign an array of
field names that contain the address information that will get parsed,
standardized, matched, and geocoded against the designated geocoding
datasets.

### Syntax

object.**InputAddressFieldNames**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write VARIANT

### Remarks

This property is required. It may be a SAFEARRAY of strings that
represent field names or a string that represents a single field name.
If any of the field names do not appear in the input recordset, a
trappable runtime error will be raised.

The set of fields is order-sensitive and must match what is expected by
the designated **InputAddressDefinition** property.

The pipe determines the required address transformation for the
specified **InputAddressDefinition** property using the
**GeocodingDirectoryService**.

In case the **GeocodingDatasetMode** property is set to
*gmgcpSingleDataset*, the specified **GeocodingDataset** is used to
determine the address transformation.

In case the **GeocodingDatasetMode** property is set to
*gmgcpVariableDataset*, the first geocoding dataset encountered in the
input recordset will be used to determine the address transformation.
The pipe parses and standardizes the input address information as per
the address transformation before passing it to the engine.
