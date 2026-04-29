# LRSPrecisionLocationService

The **LRSPrecisionLocationService** is used to calculate LRS keys,
measures, and marker offsets from X,Y locations with respect to a Linear
Referencing System (LRS), and vice versa.

[Typelib: ]{style="font-weight: bold;"}LRSPrecisionLocationServiceTLB
 [ProgID:
]{style="font-weight: bold;"}GeoMedia.LRSPrecisionLocationService

+:----------------------------------+:---------------------------+:-----+
| Properties:                       |                            |      |
+-----------------------------------+----------------------------+------+
| LRSBeginMarkerFieldName           | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| LRSBeginMeasureFieldName          | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| LRSEndMarkerFieldName             | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| LRSEndMeasureFieldName            | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| LRSGeometryFieldName              | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| LRSGeometryReversedFieldName      | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| LRSKeyFieldNames                  | Variant String \[VC++\],   | r/w  |
|                                   | String \[VB\], Variant     |      |
|                                   | \[ASP\], when there is     |      |
|                                   | only one key field.\       |      |
|                                   | \                          |      |
|                                   | Safe array of Variants or  |      |
|                                   | Strings \[VC++\], Array of |      |
|                                   | Strings \[VB\], Array of   |      |
|                                   | Variants \[ASP\], when     |      |
|                                   | there are multiple key     |      |
|                                   | fields.                    |      |
+-----------------------------------+----------------------------+------+
| LRSMeasureUnit                    | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| LRSRecordset                      | GRecordset Object          | r/w  |
+-----------------------------------+----------------------------+------+
| LRSType                           | Long Integer               | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerKeyFieldNames               | Variant String \[VC++\],   | r/w  |
|                                   | String \[VB\], Variant     |      |
|                                   | \[ASP\], when there is     |      |
|                                   | only one key field.\       |      |
|                                   | \                          |      |
|                                   | Safe array of Variants or  |      |
|                                   | Strings \[VC++\], Array of |      |
|                                   | Strings \[VB\], Array of   |      |
|                                   | Variants \[ASP\], when     |      |
|                                   | there are multiple key     |      |
|                                   | fields.                    |      |
+-----------------------------------+----------------------------+------+
| MarkerMeasureFieldName            | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerMeasureUnit                 | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerNameFieldName               | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerOffsetReadoutType           | Long                       | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerRecordset                   | GRecordset Object          | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerType                        | Long Integer               | r/w  |
+-----------------------------------+----------------------------+------+
| MeasurementReferenceSpace         | CSSReferenceSpaceConstants | r/w  |
|                                   | enum                       |      |
+-----------------------------------+----------------------------+------+
| OutputLRSKeys                     | Variant                    | r    |
+-----------------------------------+----------------------------+------+
| OutputMarkerNames                 | Variant                    | r    |
+-----------------------------------+----------------------------+------+
| OutputMarkerOffsets               | Array of Doubles           | r    |
+-----------------------------------+----------------------------+------+
| OutputMeasures                    | Array of Doubles           | r    |
+-----------------------------------+----------------------------+------+
| OutputPoints                      | Variant                    | r    |
+-----------------------------------+----------------------------+------+
| SnapTolerance                     | Double                     | r/w  |
+-----------------------------------+----------------------------+------+
| TwoD                              | Boolean                    | r/w  |
+-----------------------------------+----------------------------+------+

 

+----------------------------------------+-----------------------------------+
| [Methods:]{style="font-weight: bold;"} |                                   |
+----------------------------------------+-----------------------------------+
| LocationByMarkerOffset                 | \[in\] Variant String \[VC++\],   |
|                                        | String \[VB\], Variant \[ASP\],   |
|                                        | when there is only one key field. |
|                                        | Safe array of Variants or Strings |
|                                        | \[VC++\], Array of Strings        |
|                                        | \[VB\], Array of Variants         |
|                                        | \[ASP\], when there are multiple  |
|                                        | key fields. LRSKeys,\             |
|                                        | \[in\] String MarkerName,\        |
|                                        | \[in\] Double MarkerOffset        |
+----------------------------------------+-----------------------------------+
| LocationByMeasure                      | \[in\] Variant String \[VC++\],   |
|                                        | String \[VB\], Variant \[ASP\],   |
|                                        | when there is only one key field. |
|                                        | Safe array of Variants or Strings |
|                                        | \[VC++\], Array of Strings        |
|                                        | \[VB\], Array of Variants         |
|                                        | \[ASP\], when there are multiple  |
|                                        | key fields. LRSKeys,\             |
|                                        | \[in\] Double Measure             |
+----------------------------------------+-----------------------------------+
| LocationByPoint                        | \[in\] Point Point                |
+----------------------------------------+-----------------------------------+
