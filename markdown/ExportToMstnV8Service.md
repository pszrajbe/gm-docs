# ExportToMstnV8Service

The **ExportToMstnV8Service** object makes use of the input seed file
contents for generating the output design (*.dgn*) file. The output
design (*.dgn*) file is in MicroStation V8 format.

**Typelib:** ExportToMstnV8  **ProgID:** GeoMedia.ExportToMstnV8Service

  -------------------------- ------------------------------------------------------- -----
  **Properties:**                                                                     
  Append                     Boolean                                                 r/w
  AvailableCellNames         Variant (VT_ARRAY \| VT_BSTR)                           r/w
  AvailableModelNames        Variant (VT_ARRAY \| VT_BSTR)                           r
  CellLibraryFileName        BSTR                                                    r/w
  CellName                   BSTR                                                    r/w
  CellScaleFactor            Variant (VT_R8)                                         r/w
  Color                      Variant (VT_I2 \| VT_BSTR)                              r/w
  FillColor                  Variant (VT_I2 \| VT_BSTR)                              r/w
  Font                       Variant (VT_I2 \| VT_BSTR)                              r/w
  FontSymbol                 Variant (VT_I2 \| VT_BSTR)                              r/w
  GraphicGroup               Variant (VT_I4)                                         r/w
  InputGeometryFieldName     BSTR                                                    r/w
  InputRecordset             GRecordset                                              r/w
  Level                      Variant (VT_I4 \| VT_BSTR)                              r/w
  LinkageEntities            Variant ( VT_ARRAY \| VT_I4)                            r/w
  LinkageInformationalBits   Variant ( VT_ARRAY \| VT_BOOL)                          r/w
  LinkageOccurrences         Variant ( VT_ARRAY \| VT_I4) or (VT_ARRAY \| VT_BSTR)   r/w
  LinkageTypes               Variant ( VT_ARRAY \| VT_I4)                            r/w
  ModelName                  BSTR                                                    r/w
  OutputFileName             BSTR                                                    r/w
  ResourceFileName           BSTR                                                    r/w
  SeedFileName               BSTR                                                    r/w
  Style                      Variant (VT_I2 \| VT_BSTR)                              r/w
  TextHeight                 Variant (VT_R8)                                         r/w
  TextWidth                  Variant (VT_R8)                                         r/w
  Weight                     Variant (VT_I2 \| VT_BSTR)                              r/w
  -------------------------- ------------------------------------------------------- -----

 

+-------------------------------------------------------+---+
| **Methods:**                                          |   |
+-------------------------------------------------------+---+
| Execute                                               |   |
+-------------------------------------------------------+---+

 

+-----------------------------------+-----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| RecordProcessed                   | \[in\] Long                       |
|                                   | NumberOfRecordsProcessed\         |
|                                   | {in/out\] VARIANT_BOOL            |
|                                   | \*pvbCancelRemainingRecords       |
+-----------------------------------+-----------------------------------+
