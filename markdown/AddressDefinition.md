# AddressDefinition

The [AddressDefinition]{style="font-weight: bold;"} object defines an
address structure. It contains several address elements
([AddressElement]{style="font-weight: bold;"} objects that are organized
into an [AddressElements]{style="font-weight: bold;"} object).

[Typelib:]{style="font-weight: bold;"}
   [ProgID:]{style="font-weight: bold;"}

+-----------------------------------------+-------------------+---+
| Properties:                             |                   |   |
+-----------------------------------------+-------------------+---+
| AddressElements                         | AddressElements   | r |
+-----------------------------------------+-------------------+---+
| Description                             | String            | r |
+-----------------------------------------+-------------------+---+

 

+------------------------------------+--------------------+
| Methods:                           |                    |
+------------------------------------+--------------------+
| GenerateDescriptor                 | \[in\] String      |
|                                    | separator\         |
|                                    | \[out, retval\]    |
|                                    | String             |
+------------------------------------+--------------------+
| GetAddressElementIndex             | \[in\] String      |
|                                    | name\              |
|                                    | \[out, retval\]    |
|                                    | Long               |
+------------------------------------+--------------------+
| IsEquivalent                       | \[in\]             |
|                                    | IAddressDefinition |
|                                    | \*rhs\             |
|                                    | \[out, retval\]    |
|                                    | Boolean            |
+------------------------------------+--------------------+

 

[Related Topics:]{style="font-weight: bold;"}

[AddressElement(s)](AddressElement.htm)[\
AddressTransformation](AddressTransformation.htm)[\
GeocodingDataset](GeocodingDataset.htm)[\
GeocodingDirectoryService](GeocodingDirectoryService.htm)[\
GeocodePipe](GeocodePipe.htm)
