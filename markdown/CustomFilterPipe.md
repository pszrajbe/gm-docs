# CustomFilterPipe

The [CustomFilterPipe]{style="font-weight: bold;"} object lets you
define a filter to subset the rows of the input recordset.

**Typelib:** PDBPipe   **ProgID:** GeoMedia.CustomFilterPipe

+---------------------------+------------------------------------+-----+
| Properties:               |                                    |     |
+---------------------------+------------------------------------+-----+
| CustomFilterService       | CustomFilterService object         | r/w |
+---------------------------+------------------------------------+-----+
| InputRecordset            | GRecordset object                  | r/w |
+---------------------------+------------------------------------+-----+
| OutputRecordset           | GRecordset object                  | r   |
+---------------------------+------------------------------------+-----+
| ProgID                    | String                             | r   |
+---------------------------+------------------------------------+-----+

 

+-----------------------+---------------------+
| Methods:              |                     |
+-----------------------+---------------------+
| EvaluateRecord        | \[in\] GRecordset   |
|                       | InputRecordset      |
+-----------------------+---------------------+
| OnClose               |                     |
+-----------------------+---------------------+
| Onload                | \[out\] Object      |
|                       | ExtendedPropertySet |
+-----------------------+---------------------+
| OnSave                | \[in\] Object       |
|                       | ExtendedPropertySet |
+-----------------------+---------------------+
| ValidateInputs        | \[in\] GRecordset   |
|                       | InputRecordset      |
+-----------------------+---------------------+
