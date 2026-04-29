# ValueListFilterPipe

The **ValueListFilterPipe** takes as input one recordset, an array of
**FieldNames**, and an array of Values. Optionally, a **FilterMode** may
be specified. The input recordset is used as a building block for the
output recordset. All fields on the input recordset get carried to the
output recordset. The result is an output recordset that contains a
subset of the original input recordset.

**Typelib:** PDBPipe  **ProgID:** GeoMedia.ValueListFilterPipe

  ----------------- ------------------- -----
  **Properties:**                        
  FieldNames        Variant             r/w
  FilterMode        Long Integer        r/w
  InputRecordset    GRecordset Object   r/w
  OutputRecordset   GRecordset Object   r/w
  ValueList         Variant             r/w
  ----------------- ------------------- -----

 
