# GeocodePipe

The [GeocodePipe]{style="font-weight: bold;"} object provides a pipe
interface for geocoding. Geocoding is the act of converting descriptive
information into locations. Address geocoding is the act of doing so
when the descriptive information is in the form of an address.

[Typelib: ]{style="font-weight: bold;"}PPipe  [ProgID:
]{style="font-weight: bold;"}GeoMedia.GeocodePipe

+:-----------------------------------+:--------------------------+:-----+
| Properties:                        |                           |      |
+------------------------------------+---------------------------+------+
| GeocodingDataset                   | String                    | r/w  |
+------------------------------------+---------------------------+------+
| GeocodingDatasetMode               | Long (enum)               | r/w  |
+------------------------------------+---------------------------+------+
| GeocodingDirectory                 | String                    | r/w  |
+------------------------------------+---------------------------+------+
| GeocodingDirectoryService          | GeocodingDirectoryService | r    |
+------------------------------------+---------------------------+------+
| InputAddressDefinition             | AddressDefinition         | r/w  |
+------------------------------------+---------------------------+------+
| InputAddressFieldNames             | VARIANT                   | r/w  |
+------------------------------------+---------------------------+------+
| InputGeocodingDatasetFieldName     | String                    | r/w  |
+------------------------------------+---------------------------+------+
| InputRecordset                     | GRecordset object         | r/w  |
+------------------------------------+---------------------------+------+
| MinimumMatchScore                  | Double                    | r/w  |
+------------------------------------+---------------------------+------+
| OffsetDistance                     | Double                    | r/w  |
+------------------------------------+---------------------------+------+
| OutputGeometryFieldName            | String                    | r/w  |
+------------------------------------+---------------------------+------+
| OutputMatchedAddressFieldName      | String                    | r/w  |
+------------------------------------+---------------------------+------+
| OutputMatchScoreFieldName          | String                    | r/w  |
+------------------------------------+---------------------------+------+
| OutputMatchStatusFieldName         | String                    | r/w  |
+------------------------------------+---------------------------+------+
| OutputRecordset                    | GRecordset Object         | r    |
+------------------------------------+---------------------------+------+
| OutputStandardizedAddressFieldName | String                    | r/w  |
+------------------------------------+---------------------------+------+

Related Topics:

[AddressDefinition](AddressDefinition.htm)[\
AddressElement(s)](AddressElement.htm)\
[AddressTransformation](AddressTransformation.htm)[\
GeocodingDataset](GeocodingDataset.htm)[\
GeocodingDirectoryService](GeocodingDirectoryService.htm)
