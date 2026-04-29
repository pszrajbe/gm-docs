# CoordSystem

[CoordSystem]{style="font-weight: bold;"} defines characteristics of a
GIS coordinate system.

[Typelib:]{style="font-weight: bold;"} CCSCSServices     [ProgID:
]{style="font-weight: bold;"}CoordSystem

+-----------------------------------------------+-------------+--------+
| [Properties:]{style="font-weight: bold;"}     |             |        |
+-----------------------------------------------+-------------+--------+
| ApproxVertDataCenterAsHeightVal               | Double      | r/w    |
+-----------------------------------------------+-------------+--------+
| BaseStorageType                               | Long        | r/w    |
+-----------------------------------------------+-------------+--------+
| Description                                   | String      | r/w    |
+-----------------------------------------------+-------------+--------+
| GUID                                          | Variant     | r/w    |
+-----------------------------------------------+-------------+--------+
| GUIDType                                      | Long        | r/w    |
+-----------------------------------------------+-------------+--------+
| HeightStorageType                             | Long        | r/w    |
+-----------------------------------------------+-------------+--------+
| LonNormStorageOpt                             | Long        | r/w    |
+-----------------------------------------------+-------------+--------+
| Name                                          | String      | r/w    |
+-----------------------------------------------+-------------+--------+
| RefSpaceMgr                                   | Object      | r      |
+-----------------------------------------------+-------------+--------+
| StorageToCompMatrix                           | Variant     | r/w    |
+-----------------------------------------------+-------------+--------+
| StorageToPaperScale                           | Double      | r      |
+-----------------------------------------------+-------------+--------+
| StorageToProjectionScale                      | Double      | r      |
+-----------------------------------------------+-------------+--------+

 

+-------------------------------------------+---------------------+
| [Methods:]{style="font-weight: bold;"}    |                     |
+-------------------------------------------+---------------------+
| ChangeGUID                                |                     |
+-------------------------------------------+---------------------+
| Clone                                     | \[out\] Object      |
|                                           | ppCoordSys          |
+-------------------------------------------+---------------------+
| CopyTo                                    | \[in\] Object       |
|                                           | pCoordSys           |
+-------------------------------------------+---------------------+
| FormatGCoordSystemTableRow                | \[in, out\] Variant |
|                                           | RowFmt              |
+-------------------------------------------+---------------------+
| GetApproxHorizDataCenterAsGeocPntVal      | \[out\] Double      |
|                                           | pGeoX,\             |
|                                           | \[out\] Double      |
|                                           | pGeoY,\             |
|                                           | \[out\] Double      |
|                                           | pGeoZ               |
+-------------------------------------------+---------------------+
| GetApproxHorizDataCenterAsGeogPntVal      | \[out\] Double      |
|                                           | pLongitude,\        |
|                                           | \[out\] Double      |
|                                           | pLatitude           |
+-------------------------------------------+---------------------+
| GetApproxHorizDataCenterAsPaperPntVal     | \[out\] Double      |
|                                           | pPaperX,\           |
|                                           | \[out\] Double      |
|                                           | pPaperY             |
+-------------------------------------------+---------------------+
| GetApproxHorizDataCenterAsProjPntVal      | \[out\] Double      |
|                                           | pProjectionX,\      |
|                                           | \[out\] Double      |
|                                           | pProjectionY        |
+-------------------------------------------+---------------------+
| GetHorizResByAngAlongGroundVal            | \[out\] Double      |
|                                           | pMagVal,\           |
|                                           | \[out\] String      |
|                                           | pUnitStr            |
+-------------------------------------------+---------------------+
| GetHorizResByGroundDistVal                | \[out\] Double      |
|                                           | pMagVal,\           |
|                                           | \[out\] String      |
|                                           | pUnitStr            |
+-------------------------------------------+---------------------+
| GetHorizResByPaperDistVal                 | \[out\] Double      |
|                                           | pMagVal,\           |
|                                           | \[out\] String      |
|                                           | pUnitStr            |
+-------------------------------------------+---------------------+
| GetStorageMeridianConvergence             | \[in\] Double       |
|                                           | Longitude,\         |
|                                           | \[in\] Double       |
|                                           | Latitude,\          |
|                                           | \[in\] Double       |
|                                           | Height,\            |
|                                           | \[out\] Double      |
|                                           | StorageConv         |
+-------------------------------------------+---------------------+
| GetVertResByHeightVal                     | \[out\] Double      |
|                                           | pMagVal,\           |
|                                           | \[out\] String      |
|                                           | pUnitStr            |
+-------------------------------------------+---------------------+
| GetVertResByPaperHeightVal                | \[out\] Double      |
|                                           | pMagVal,\           |
|                                           | \[out\] String      |
|                                           | pUnitStr            |
+-------------------------------------------+---------------------+
| IsEssentiallyIdentical                    | \[in\] Object       |
|                                           | pCoordSystem,\      |
|                                           | \[out\] Boolean     |
|                                           | pIsIdentical        |
+-------------------------------------------+---------------------+
| IsExactlyIdentical                        | \[in\] Object       |
|                                           | pCoordSystem,\      |
|                                           | \[out\] Boolean     |
|                                           | pIsExactlyIdentical |
+-------------------------------------------+---------------------+
| IsTransformationValid                     | \[in\] Long         |
|                                           | InputPointType,\    |
|                                           | \[in\] Long         |
|                                           | InputSpaceID,\      |
|                                           | \[in\] Long         |
|                                           | OutputPointType,\   |
|                                           | \[in\] Long         |
|                                           | OutputSpaceID,\     |
|                                           | \[out\] Boolean     |
|                                           | lpIsValid           |
+-------------------------------------------+---------------------+
| LoadFromFile                              | \[in\] String       |
|                                           | FileName            |
+-------------------------------------------+---------------------+
| LoadFromGCoordSystemTableRowFormat        | \[in\] Variant      |
|                                           | RowFormat           |
+-------------------------------------------+---------------------+
| LoadFromMGEFileSecondaryCoordSystem       | \[in\] String       |
|                                           | FileName            |
+-------------------------------------------+---------------------+
| SaveToFile                                | \[in\] String       |
|                                           | FileName            |
+-------------------------------------------+---------------------+
| SaveToPRJFile                             | \[in\] BSTR         |
|                                           | FileName            |
+-------------------------------------------+---------------------+
| SetApproxHorizDataCenterAsGeocPntVal      | \[in\] Double       |
|                                           | GeocentricX,\       |
|                                           | \[in\] Double       |
|                                           | GeocentricY,\       |
|                                           | \[in\] Double       |
|                                           | GeocentricZ         |
+-------------------------------------------+---------------------+
| SetApproxHorizDataCenterAsGeogPntVal      | \[in\] Double       |
|                                           | Longitude,\         |
|                                           | \[in\] Double       |
|                                           | Latitude            |
+-------------------------------------------+---------------------+
| SetApproxHorizDataCenterAsPaperPntVal     | \[in\] Double       |
|                                           | PaperX,\            |
|                                           | \[in\] Double       |
|                                           | PaperY              |
+-------------------------------------------+---------------------+
| SetApproxHorizDataCenterAsProjPntVal      | \[in\] Double       |
|                                           | ProjectionX,\       |
|                                           | \[in\] Double       |
|                                           | ProjectionY         |
+-------------------------------------------+---------------------+
| SetHorizResByAngAlongGroundVal            | \[in\] Double       |
|                                           | MagVal,\            |
|                                           | \[in\] String       |
|                                           | UnitStr             |
+-------------------------------------------+---------------------+
| SetHorizResByGroundDistVal                | \[in\] Double       |
|                                           | MagVal,\            |
|                                           | \[in\] String       |
|                                           | UnitStr             |
+-------------------------------------------+---------------------+
| SetHorizResByPaperDistVal                 | \[in\] Double       |
|                                           | MagVal,\            |
|                                           | \[in\] String       |
|                                           | UnitStr             |
+-------------------------------------------+---------------------+
| SetVertResByHeightVal                     | \[in\] Double       |
|                                           | MagVal,\            |
|                                           | \[in\] String       |
|                                           | UnitStr             |
+-------------------------------------------+---------------------+
| SetVertResByPaperHeightVal                | \[in\] Double       |
|                                           | MagVal,\            |
|                                           | \[in\] String       |
|                                           | UnitStr             |
+-------------------------------------------+---------------------+
| TransformPoint                            | \[in\] Long         |
|                                           | InputPtType,\       |
|                                           | \[in\] Long         |
|                                           | InputSpaceID,\      |
|                                           | \[in\] Long         |
|                                           | OutputType,\        |
|                                           | \[in\] Long         |
|                                           | OutSpaceID,\        |
|                                           | \[out\] Double pX,\ |
|                                           | \[out\] Double pY,\ |
|                                           | \[out\] Double pZ   |
+-------------------------------------------+---------------------+
| TransformPoints                           | \[in\] Long         |
|                                           | InType,\            |
|                                           | \[in\] Long         |
|                                           | InputID,\           |
|                                           | \[in\] Long         |
|                                           | OutType,\           |
|                                           | \[in\] Long         |
|                                           | OutputID,\          |
|                                           | \[in\] Long Count,\ |
|                                           | \[in, out\] Variant |
|                                           | pPoints             |
+-------------------------------------------+---------------------+
