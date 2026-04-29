# ExportToAutoCADService

The [ExportToAutoCADService]{style="font-weight: bold;"} object lets you
export spatial data from any GDO compliant read/write or read-only
warehouse connection to AutoCAD DWG or DXF format. The service lets you
create a new DWG/DXF file or append to an existing one.

[Typelib: ]{style="font-weight: bold;"}ExACSrv   [ProgID:
]{style="font-weight: bold;"}GeoMedia.ExportToAutoCADService

  ------------------------- ------------------------------- -----
  Properties:                                                
  Append                    Boolean                         r/w
  AttributeExportMode       Long                            r/w
  AvailableBlockNames       Variant (VT_ARRAY \| VT_BSTR)   r
  AvailableLineTypeNames    Variant                         r
  AvailableLinkPathNames    Variant                         r
  AvailableTextStyleNames   Variant                         r
  BlockDrawingFileName      BSTR                            r/w
  BlockName                 Variant (VT_BSTR)               r/w
  BlockScaleFactor          Variant (VT_R8)                 r/w
  Color                     Long                            r/w
  ExistingLayerNames        Variant                         r
  FontName                  BSTR                            r/w
  InputGeometryFieldName    BSTR                            r/w
  InputRecordset            GRecordset                      r/w
  LayerIsFrozen             Boolean                         r/w
  LayerIsLocked             Boolean                         r/w
  LayerIsOn                 Boolean                         r/w
  LayerName                 String                          r/w
  LayerNameFieldName        BSTR                            r/w
  LineThickness             Double                          r/w
  LineTypeName              BSTR                            r/w
  LineTypesFileName         BSTR                            r/w
  LineWidth                 Double                          r/w
  LinkFieldName             Variant                         r/w
  LinkPath                  Variant                         r/w
  LinkPathName              Variant                         r/w
  OutputFileName            BSTR                            r/w
  OutputFileType            Long                            r/w
  OutputFileVersion         Long                            r/w
  OutputGeometryDimension   Long                            r/w
  TextHeight                Double                          r/w
  TextStyleName             BSTR                            r/w
  ------------------------- ------------------------------- -----

 

+---------------------------------------------------------+---+
| Methods:                                                |   |
+---------------------------------------------------------+---+
| Execute                                                 |   |
+---------------------------------------------------------+---+

 

+-----------------------------------+-----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| RecordProcessed                   | \[in\] Long                       |
|                                   | NumberOfRecordsProcessed\         |
|                                   | \[in/out\] VARIANT_BOOL           |
|                                   | \*pvbCancelRemainingRecords       |
+-----------------------------------+-----------------------------------+
