# CustomDataPipe

The [CustomDataPipe]{style="font-weight: bold;"} is a pipe object that
creates and manages a block of memory that is used as a cache for data
that can be provided directly through the standard GRecordset interface,
or that can be imported from a given recordset.

[Typelib:]{style="font-weight: bold;"} PDBPipe [ 
ProgID:]{style="font-weight: bold;"} GeoMedia.CustomDataPipe

  ----------------- ------------ -----
  Properties:                     
  GFields           GFields      r
  OutputRecordset   GRecordset   r
  OutputUpdatable   Boolean      r/w
  ----------------- ------------ -----

 

+-------------------+-----------------------------+
| Methods:          |                             |
+-------------------+-----------------------------+
| ClearAll          |                             |
+-------------------+-----------------------------+
| ClearData         |                             |
+-------------------+-----------------------------+
| CreateField       | \[in\] Variant vName,\      |
|                   | \[in\] Variant Type,\       |
|                   | \[in\] Variant Size         |
+-------------------+-----------------------------+
| GetExtension      | \[in\] String bstrName      |
+-------------------+-----------------------------+
| Import            | \[in\] Variant vInput,\     |
|                   | \[in\] Variant vRows        |
+-------------------+-----------------------------+
| SetFieldExtension | \[in\] GField pAddedField,\ |
|                   | \[in\] String bstrName,\    |
|                   | \[in\] Object pExtension    |
+-------------------+-----------------------------+
