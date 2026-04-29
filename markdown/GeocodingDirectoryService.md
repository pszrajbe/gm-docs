# GeocodingDirectoryService

The [GeocodingDirectoryService]{style="font-weight: bold;"} is an object
that allows client software to easily obtain information about the
geocoding datasets contained in the directory, along with address format
definitions.

[Typelib:]{style="font-weight: bold;"} PService    
[ProgID:]{style="font-weight: bold;"}
GMService.GeocodingDirectoryService

+-----------------------------------------+---------------------------------------+-------+
| Properties:                             |                                       |       |
+-----------------------------------------+---------------------------------------+-------+
| AddressDefinitions                      | GMCollection of AddressDefinition     | r     |
|                                         | objects                               |       |
+-----------------------------------------+---------------------------------------+-------+
| DatasetNames                            | Array of Strings                      | r     |
+-----------------------------------------+---------------------------------------+-------+

 

+------------------------------------+-----------------------------------+
| Methods:                           |                                   |
+------------------------------------+-----------------------------------+
| GetAddressDefinitionsByDatasetName | \[in\] String DatasetName,\       |
|                                    | \[out,retval\]                    |
|                                    | DatasetNameGMCollection of        |
|                                    | AddressDefinitions objects        |
+------------------------------------+-----------------------------------+
| GetAddressTransformation           | \[in\] String DatasetName,\       |
|                                    | \[in\] AddressDefinition          |
|                                    | SelectedDefinition\               |
|                                    | \[out,retval\]                    |
|                                    | AddressTransformation object      |
+------------------------------------+-----------------------------------+
| GetDatasetByName                   | \[in\] String DatasetName,\       |
|                                    | \[out, retval\] GeocodingDataset  |
|                                    | object                            |
+------------------------------------+-----------------------------------+
| GetDatasetNamesByAddressDefinition | \[in\] AddressDefinition          |
|                                    | AddressDefinition\                |
|                                    | \[out, retval\] Array of Strings  |
+------------------------------------+-----------------------------------+
| LoadDirectory                      | \[in\] String Filename            |
+------------------------------------+-----------------------------------+

 

+-----------------------------------+-----------------------------------+
| **Events**                        |                                   |
+-----------------------------------+-----------------------------------+
| ErrorOccurred                     | \[in\] Long ErrNo,\               |
|                                   | \[in\] String ErrSrc,\            |
|                                   | \[in\] ErrDesc ErrDesc,\          |
|                                   | \[in\] Boolean bContinue          |
+-----------------------------------+-----------------------------------+

 

[R]{style="font-weight: bold;"}[elated
Topics:]{style="font-weight: bold;"}

[AddressDefinition](AddressDefinition.htm)[\
AddressElement(s)](AddressElement.htm)\
[AddressTransformation](AddressTransformation.htm)[\
GeocodingDataset](GeocodingDataset.htm)[\
](GeocodingDirectoryService.htm)[GeocodePipe](GeocodePipe.htm)
