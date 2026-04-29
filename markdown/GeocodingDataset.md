# GeocodingDataset

The [GeocodingDataset]{style="font-weight: bold;"} object has properties
to allow for one or more implementations of a geocoding interface, and
to connect to the relevant datasource as required by that
implementation.

[Typelib:]{style="font-weight: bold;"} PService    
[ProgID:]{style="font-weight: bold;"} GMService.GeocodingDataset

+-----------------------------------------+-------------------------+---+
| Properties:                             |                         |   |
+-----------------------------------------+-------------------------+---+
| AddressDefinition                       | AddressDefinition       | r |
|                                         | object                  |   |
+-----------------------------------------+-------------------------+---+
| Capabilities                            | Integer                 | r |
+-----------------------------------------+-------------------------+---+
| CoordSystem                             | CoordSystem object      | r |
+-----------------------------------------+-------------------------+---+
| Description                             | String                  | r |
+-----------------------------------------+-------------------------+---+
| GeocodingEngineType                     | String                  | r |
+-----------------------------------------+-------------------------+---+
| Name                                    | String                  | r |
+-----------------------------------------+-------------------------+---+
| ReverseGeocodingEngineType              | String                  | r |
+-----------------------------------------+-------------------------+---+
| Source                                  | String                  | r |
+-----------------------------------------+-------------------------+---+

 

+----------------------------------------+--------+
| Methods:                               |        |
+----------------------------------------+--------+
| GetBoundingBox                         | \[in\] |
|                                        | Double |
|                                        | xMin,\ |
|                                        | \[in\] |
|                                        | Double |
|                                        | yMin,  |
|                                        |        |
|                                        | \[in\] |
|                                        | Double |
|                                        | xMax,  |
|                                        |        |
|                                        | \[in\] |
|                                        | Double |
|                                        | yMax   |
+----------------------------------------+--------+

 

[Related Topics:]{style="font-weight: bold;"}

[AddressDefinition](AddressDefinition.htm)[\
AddressElement(s)](AddressElement.htm)\
[AddressTransformation](AddressTransformation.htm)[\
](GeocodingDataset.htm)[GeocodingDirectoryService](GeocodingDirectoryService.htm)[\
GeocodePipe](GeocodePipe.htm)
