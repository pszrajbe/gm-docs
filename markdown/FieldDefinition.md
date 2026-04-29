# FieldDefinition / FieldDefinitions

The [FieldDefinition]{style="font-weight: bold;"} interface provides
information for the definition of a field in the recordset output by
[SchemaProjectionPipe]{style="font-weight: bold;"}, including its source
field in the input recordset, the name of the output field, and whether
it is read-only.

[Typelib:]{style="font-weight: bold;"} PDBPipe  
[ProgID:]{style="font-weight: bold;"} GeoMedia.FieldDefinition

+-------------------------------------+----------------------+-----+
| Properties:                         |                      |     |
+-------------------------------------+----------------------+-----+
| Attributes                          | Long                 | r/w |
+-------------------------------------+----------------------+-----+
| ForceReadOnly                       | Boolean              | r/w |
+-------------------------------------+----------------------+-----+
| InputName                           | String               | r   |
+-------------------------------------+----------------------+-----+
| OutputName                          | String               | r/w |
+-------------------------------------+----------------------+-----+

 

+-----------------------------+----------+
| Methods:                    |          |
+-----------------------------+----------+
| GetExtension                | \[in\]   |
|                             | String   |
|                             | bstrName |
+-----------------------------+----------+

The [FieldDefinitions]{style="font-weight: bold;"} interface is a
collection of FieldDefinition objects.

[Typelib:]{style="font-weight: bold;"} PDBPipe  
[ProgID:]{style="font-weight: bold;"} GeoMedia.FieldDefinitions

  ------------- ----------------- ---
  Properties:                      
  Count         Long              r
  Item          FieldDefinition   r
  ------------- ----------------- ---

 

+----------+-------------------------------+
| Methods: |                               |
+----------+-------------------------------+
| Add      | \[in\] String bstrInputName   |
+----------+-------------------------------+
| Delete   | \[in\] String bstrInputName   |
+----------+-------------------------------+
| Move     | \[in\] String bstrInputName,\ |
|          | \[in\] Variant vBeforeIndex,\ |
|          | \[in\] Variant vAfterIndex    |
+----------+-------------------------------+
