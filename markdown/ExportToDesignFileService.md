# ExportToDesignFileService

The[ ExportToDesignFileService]{style="font-weight: bold;"} object
provides an automation model for an application developer to export
geometry data from any GDO compliant read/write or read-only warehouse
connection to the Microstation design file (.dgn) format. The service
supports exporting geometry to a 2D or 3D design file.

[Typelib: ]{style="font-weight: bold;"}ExDgnSrv   [ProgID:
]{style="font-weight: bold;"}GeoMedia.ExportToDesignFileService

  -------------------------- ------------ -----
  Properties:                              
  Append                     Boolean      r/w
  Color                      Variant      r/w
  Font                       Variant      r/w
  FontSymbol                 Variant      r/w
  GraphicGroup               Variant      r/w
  InputGeometryFieldName     String       r/w
  InputRecordset             GRecordset   r/w
  Level                      Variant      r/w
  LinkageEntities            Variant      r/w
  LinkageInformationalBits   Variant      r/w
  LinkageOccurrences         Variant      r/w
  LinkageTypes               Variant      r/w
  OutputFileName             String       r/w
  ResourceFileName           String       r/w
  SeedFileName               String       r/w
  Style                      Variant      r/w
  TextHeight                 Variant      r/w
  TextWidth                  Variant      r/w
  Weight                     Variant      r/w
  -------------------------- ------------ -----

 

+-------------------------------------------------------+---+
| Methods:                                              |   |
+-------------------------------------------------------+---+
| Execute                                               |   |
+-------------------------------------------------------+---+

 

+-----------------------------------+-----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| RecordProcessed                   | \[in\] Long                       |
|                                   | NumberOfRecordsProcessed\         |
|                                   | {in/out\] VARIANT_BOOL \*pvb      |
|                                   | CancelRemainingRecords            |
+-----------------------------------+-----------------------------------+
