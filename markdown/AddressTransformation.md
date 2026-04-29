# AddressTransformation

The [AddressTransformation]{style="font-weight: bold;"} object provides
a way to transform postal addresses from one (source) format to another
(target) format. It can also perform the reverse transformation (that
is, from the target to source formats).

[Typelib:]{style="font-weight: bold;"}
   [ProgID:]{style="font-weight: bold;"}

+-----------------------------------------+-------------------+-----+
| Properties:                             |                   |     |
+-----------------------------------------+-------------------+-----+
| Name                                    | String            | r   |
+-----------------------------------------+-------------------+-----+
| SourceAddressDefinition                 | AddressDefinition | r   |
+-----------------------------------------+-------------------+-----+
| TargetAddressDefinition                 | AddressDefinition | r/w |
+-----------------------------------------+-------------------+-----+

 

+-------------------------------+--------------------------+
| Methods:                      |                          |
+-------------------------------+--------------------------+
| GetTransformationErrorInfo    | \[in\] Long              |
|                               | result_index,\           |
|                               | \[out\] enum             |
|                               | TransformationErrorCode  |
|                               | \*error_code ,\          |
|                               | \[out\] Variant          |
|                               | \*extra_info             |
+-------------------------------+--------------------------+
| GetTransformationResult       | \[in\] Long              |
|                               | result_index,\           |
|                               | \[in/out\] Variant       |
|                               | result\                  |
|                               | \[out,retval\] enum      |
|                               | TransformationResultType |
+-------------------------------+--------------------------+
| Transform                     | \[in/out\] Variant       |
|                               | \*source_address\        |
|                               | \[out,retval\] Long      |
+-------------------------------+--------------------------+
| TransformBack                 | \[in\] Variant v1,\      |
|                               | \[in\] Variant v2,\      |
|                               | \[in/out\] Variant       |
|                               | \*result                 |
+-------------------------------+--------------------------+

 

 

[Related Topics:]{style="font-weight: bold;"}

[AddressDefinition](AddressDefinition.htm)\
[AddressElement(s)](AddressElement.htm)\
[GeocodingDataset](GeocodingDataset.htm)\
[GeocodingDirectoryService](GeocodingDirectoryService.htm)\
[GeocodePipe](GeocodePipe.htm)
