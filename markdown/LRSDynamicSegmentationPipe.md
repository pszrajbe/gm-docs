# LRSDynamicSegmentationPipe

The **LRSDynamicSegmentationPipe** is designed to generate geometry for
data in a recordset that contains dynamic segmentation events.

[Typelib: ]{style="font-weight: bold;"}LRSDynamicSegmentationPipeTLB
 [ProgID:
]{style="font-weight: bold;"}GeoMedia.LRSDynamicSegmentationPipe

+:----------------------------------+:---------------------------+:-----+
| Properties:                       |                            |      |
+-----------------------------------+----------------------------+------+
| AlignPointsToLRS                  | Boolean                    | r-w  |
+-----------------------------------+----------------------------+------+
| AttributeOffsetFieldName          | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| AttributeOffsetScale              | Double                     | r-w  |
+-----------------------------------+----------------------------+------+
| EventAlternateUnit                | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| EventCoordSystem                  | DGMCoordSystem Object      | r-w  |
+-----------------------------------+----------------------------+------+
| EventFirstFieldName               | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| EventFourthFieldName              | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| EventKeyFieldNames                | Variant String \[VC++\],   | r-w  |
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
| EventMeasureUnit                  | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| EventRecordset                    | GRecordset Object          | r-w  |
+-----------------------------------+----------------------------+------+
| EventReferenceType                | Long Integer               | r-w  |
+-----------------------------------+----------------------------+------+
| EventSecondFieldName              | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| EventSnapTolerance                | Double                     | r-w  |
+-----------------------------------+----------------------------+------+
| EventThirdFieldName               | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| EventType                         | Long Integer               | r-w  |
+-----------------------------------+----------------------------+------+
| LRSBeginMarkerFieldName           | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| LRSBeginMeasureFieldName          | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| LRSEndMarkerFieldName             | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| LRSEndMeasureFieldName            | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| LRSGeometryFieldName              | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| LRSGeometryReversedFieldName      | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| LRSKeyFieldNames                  | Variant String \[VC++\],   | r-w  |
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
| LRSMeasureUnit                    | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| LRSRecordset                      | GRecordset Object          | r-w  |
+-----------------------------------+----------------------------+------+
| LRSType                           | Long Integer               | r-w  |
+-----------------------------------+----------------------------+------+
| MarkerKeyFieldNames               | Variant String \[VC++\],   | r-w  |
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
| MarkerMeasureFieldName            | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| MarkerMeasureUnit                 | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| MarkerNameFieldName               | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| MarkerRecordset                   | GRecordset Object          | r-w  |
+-----------------------------------+----------------------------+------+
| MarkerType                        | Long Integer               | r-w  |
+-----------------------------------+----------------------------+------+
| MeasurementReferenceService       | CSSReferenceSpaceConstants | r-w  |
|                                   | enum                       |      |
+-----------------------------------+----------------------------+------+
| NumericOffset                     | Double                     | r-w  |
+-----------------------------------+----------------------------+------+
| OffsetUnit                        | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| OutputGeometryFieldName           | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| OutputRecordset                   | GRecordset Object          | r-w  |
+-----------------------------------+----------------------------+------+
| OutputStatusFieldName             | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| PointRotationAngle                | Double                     | r-w  |
+-----------------------------------+----------------------------+------+
| PointRotationAngleFieldName       | String                     | r-w  |
+-----------------------------------+----------------------------+------+
| TwoD                              | Boolean                    | r-w  |
+-----------------------------------+----------------------------+------+
