# IGMCustomFieldsService

The IGMCustomFieldsService interface defines the specification for
user-defined service objects that are used in conjunction with the
[CustomFieldsPipe]{style="font-weight: bold;"} object.

[Typelib:]{style="font-weight: bold;"} PDBPipe  [ProgID:]{style="font-weight: bold;"}
n/a

  --------------------- ------------------------ -----
  Properties:                                     
  CustomFieldsService   IGMCustomFieldsService   r/w
  InputRecordset        GRecordset               r/w
  OutputRecordset       GRecordset               r
  ProgID                String                   r
  --------------------- ------------------------ -----

 

+-----------------------------------+-----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| CreateField                       | \[out\] String Name,\             |
|                                   | \[out\] Integer Type,\            |
|                                   | \[out\] Variant SubType,\         |
|                                   | \[out\] Variant                   |
|                                   | CoordinateSystemExtension         |
+-----------------------------------+-----------------------------------+
| OnClose                           |                                   |
+-----------------------------------+-----------------------------------+
| OnLoad                            | \[out\] Object                    |
|                                   | ExtendedPropertySet               |
+-----------------------------------+-----------------------------------+
| OnSave                            | \[in\] Object ExtendedPropertySet |
+-----------------------------------+-----------------------------------+
| PopulateField                     | \[in\] GRecordset                 |
|                                   | InputRecordSet,\                  |
|                                   | \[in\] GRecordset                 |
|                                   | OutputRecordset,\                 |
|                                   | \[in\] Gfield AddedField          |
+-----------------------------------+-----------------------------------+
| SetupFields                       | \[in\] GRecordset                 |
|                                   | InputRecordset,\                  |
|                                   | \[in\] GRecordset                 |
|                                   | OutputRecordset,\                 |
|                                   | \[in\] IGMCustomField             |
|                                   | CustomFieldInterface              |
+-----------------------------------+-----------------------------------+
| ValidateInputs                    | \[in\] GRecordset InputRecordset  |
+-----------------------------------+-----------------------------------+
