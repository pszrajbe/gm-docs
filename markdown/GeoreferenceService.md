# GeoreferenceService

The [GeoreferenceService]{style="font-weight: bold;"} object provides a
means for the reading and writing of coverage georeferencing
information, particularly for GeoTIFF images; also, for the translation
of third-party georeferencing specifications in terms of Intergraph\'s
coordinate system definitions.

[Typelib: ]{style="font-weight: bold;"}PRaster   [ProgID:
]{style="font-weight: bold;"}GeoMedia.GeoreferenceService

 

+----------------------------------+-----------------------+
| Methods:                         |                       |
+----------------------------------+-----------------------+
| GetCoordSystemFromCoverageSource | \[in\] String         |
|                                  | coverageSource,\      |
|                                  | \[out,retval\]        |
|                                  | CoordSystem           |
+----------------------------------+-----------------------+
| GetCoordSystemFromCRSCode        | \[in\] Long nCRSCode\ |
|                                  | \[out,retval\]        |
|                                  | CoordSystem           |
+----------------------------------+-----------------------+
| GetCoordSystemFromEPSGCode       | \[in\] Long           |
|                                  | EPSGCode,\            |
|                                  | \[out,retval\]        |
|                                  | CoordSystem           |
+----------------------------------+-----------------------+
| GetCoordSystemFromWKTEXT         | \[in\] String         |
|                                  | strWKTEXT,\           |
|                                  | \[out,retval\]        |
|                                  | CoordSystem           |
+----------------------------------+-----------------------+
| GetCRSCodeFromCoordSystem        | \[in\] CoordSystem    |
|                                  | pCoordSystem,\        |
|                                  | \[out,retval\] Long   |
+----------------------------------+-----------------------+
| GetEPSGCodeFromCoordSystem       | \[in\] CoordSystem    |
|                                  | pCoordSystem,\        |
|                                  | \[out,retval\] Long   |
+----------------------------------+-----------------------+
| GetFootprintFromCoverageSource   | \[in\] String         |
|                                  | coverageSource,\      |
|                                  | \[in\] Boolean        |
|                                  | bTransformFootprint,\ |
|                                  | \[out,retval\]        |
|                                  | Variant               |
+----------------------------------+-----------------------+
| GetRasterToWorldMatrix           | \[in\] String         |
|                                  | coverageSource,\      |
|                                  | \[out,retval\] Matrix |
+----------------------------------+-----------------------+
| GetWKTEXTFromCoordSystem         | \[in\] CoordSystem    |
|                                  | pCoordSystem,\        |
|                                  | \[out,retval\] String |
+----------------------------------+-----------------------+
| GetWorldToRasterMatrix           | \[in\] String         |
|                                  | coverageSource,\      |
|                                  | \[out,retval\] Matrix |
+----------------------------------+-----------------------+
| WriteGeoTIFFTagsFromCoordSystem  | \[in\] String         |
|                                  | TIFFRasterFilename,\  |
|                                  | \[in\] CoordSystem    |
|                                  | pCoordSystem,\        |
|                                  | \[in\] Matrix         |
|                                  | pMatrix,\             |
|                                  | \[in\] Boolean        |
|                                  | bCreateWorldFile,\    |
|                                  | \[in\] Boolean        |
|                                  | bReplaceExistingTags  |
+----------------------------------+-----------------------+

 
