# AddressElement / AddressElements

The [AddressElement]{style="font-weight: bold;"} object defines a single
address element within the address format.

[Typelib:]{style="font-weight: bold;"}
       [ProgID:]{style="font-weight: bold;"}

+-----------------------------------------+-------------------+---+
| Properties:                             |                   |   |
+-----------------------------------------+-------------------+---+
| Description                             | String            | r |
+-----------------------------------------+-------------------+---+
| IsRequired                              | Boolean           | r |
+-----------------------------------------+-------------------+---+
| Name                                    | String            | r |
+-----------------------------------------+-------------------+---+
| SuggestedFieldNames                     | Variant           | r |
+-----------------------------------------+-------------------+---+

 

[The]{style="font-weight: normal;"} AddressElements [object is a
collection of the address elements
(]{style="font-weight: normal;"}AddressElement [objects). It allows you
to access any of them by its index or
name.]{style="font-weight: normal;"}

+----------------------------------+----------------------+---+
| Properties:                      |                      |   |
+----------------------------------+----------------------+---+
| Count                            | Long                 | r |
+----------------------------------+----------------------+---+

 

+:----------------------+-----------------+
| Methods:              |                 |
+-----------------------+-----------------+
| Item                  | \[in\] Variant  |
|                       | Index,\         |
|                       | \[out, retval\] |
|                       | IAddressElement |
+-----------------------+-----------------+

 

[Related Topics:]{style="font-weight: bold;"}

[AddressDefinition](AddressDefinition.htm)[\
](AddressElement.htm)[AddressTransformation](AddressTransformation.htm)[\
GeocodingDataset](GeocodingDataset.htm)[\
GeocodingDirectoryService](GeocodingDirectoryService.htm)[\
GeocodePipe](GeocodePipe.htm)
