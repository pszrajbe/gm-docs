# IGMCustomField

The **IGMCustomField** interface is a dispatch interface of the
**CustomFieldsPipe** object that lets you create additional fields on
the output recordset.

**Typelib:**   **ProgID:** n/a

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
| CreateField                       | \[out\] String Name\              |
|                                   | \[out\] Integer Type\             |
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
| PopulateField                     | \[in\] GRecordset InputRecordSet\ |
|                                   | \[in\] GRecordset                 |
|                                   | OutputRecordset\                  |
|                                   | \[in\] Gfield AddedField          |
+-----------------------------------+-----------------------------------+
| SetupFields                       | \[in\] GRecordset InputRecordset\ |
|                                   | \[in\] GRecordset                 |
|                                   | OutputRecordset\                  |
|                                   | \[in\] IGMCustomField             |
|                                   | CustomFieldInterface              |
+-----------------------------------+-----------------------------------+
| ValidateInputs                    | \[in\] GRecordset InputRecordset  |
+-----------------------------------+-----------------------------------+
