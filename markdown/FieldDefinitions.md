# FieldDefinitions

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
