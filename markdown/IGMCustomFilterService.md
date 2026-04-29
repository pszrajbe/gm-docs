# IGMCustomFilterService

The [IGMCustomFilterService]{style="font-weight: bold;"} interface
defines the specification for user-defined service objects that are used
in conjunction with the CustomFilterPipe object.

[Typelib:]{style="font-weight: bold;"} PDBPipe  
[ProgID:]{style="font-weight: bold;"} n/a

  --------------------- ---------------------------- -----
  Properties:                                         
  CustomFilterService   CustomFilterService object   r/w
  InputRecordset        GRecordset object            r/w
  OutputRecordset       GRecordset object            r
  ProgID                String                       r
  --------------------- ---------------------------- -----

 

  ---------------- ------------------------------------
  Methods:          
  EvaluateRecord   \[in\] GRecordset InputRecordset
  OnClose           
  Onload           \[out\] Object ExtendedPropertySet
  OnSave           \[in\] Object ExtendedPropertySet
  ValidateInputs   \[in\] GRecordset InputRecordset
  ---------------- ------------------------------------
