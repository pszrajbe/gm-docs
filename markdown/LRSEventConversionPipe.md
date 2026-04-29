# LRSEventConversionPipe

The [LRSEventConversionPipe]{style="font-weight: bold;"} is designed to
convert event data from any supported event reference type to any other
supported event reference type.

[Typelib: ]{style="font-weight: bold;"}GMEvConversionPipe  [ProgID:
]{style="font-weight: bold;"}GeoMedia.LRSEventConversionPipe

+:----------------------------------+:---------------------------+:-----+
| Properties:                       |                            |      |
+-----------------------------------+----------------------------+------+
| EventAlternateUnit                | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| EventCoordSystem                  | DGMCoordSystem object      | r/w  |
+-----------------------------------+----------------------------+------+
| EventFirstFieldName               | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| EventFourthFieldName              | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| EventKeyFieldNames                | Variant String \[VC++\],   | r/w  |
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
| EventMeasureUnit                  | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| EventRecordset                    | GRecordset Object          | r/w  |
+-----------------------------------+----------------------------+------+
| EventReferenceType                | Long Integer               | r/w  |
+-----------------------------------+----------------------------+------+
| EventSecondFieldName              | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| EventSnapTolerance                | Double                     | r/w  |
+-----------------------------------+----------------------------+------+
| EventThirdFieldName               | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| EventType                         | Long Integer               | r/w  |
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
| MarkerKeyFieldNames               | Read-Write Variant String  | r/w  |
|                                   | \[VC++\], String \[VB\],   |      |
|                                   | Variant \[ASP\], when      |      |
|                                   | there is only one key      |      |
|                                   | field.                     |      |
|                                   |                            |      |
|                                   | Read-Write Safe array of   |      |
|                                   | Variants or Strings        |      |
|                                   | \[VC++\], Array of Strings |      |
|                                   | \[VB\], Array of Variants  |      |
|                                   | \[ASP\], when there are    |      |
|                                   | multiple key fields.       |      |
+-----------------------------------+----------------------------+------+
| MarkerMeasureFieldName            | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerMeasureUnit                 | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerNameFieldName               | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerRecordset                   | GRecordset object          | r/w  |
+-----------------------------------+----------------------------+------+
| MarkerType                        | Long Integer               | r/w  |
+-----------------------------------+----------------------------+------+
| MeasurementReferenceSpace         | CSSReferenceSpaceConstants | r/w  |
|                                   | enum                       |      |
+-----------------------------------+----------------------------+------+
| OutputCoordSystem                 | DGMCoordSystem object      | r/w  |
+-----------------------------------+----------------------------+------+
| OutputEventFirstFieldName         | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| OutputEventFourthFieldName        | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| OutputEventReferenceType          | Long Integer               | r/w  |
+-----------------------------------+----------------------------+------+
| OutputEventSecondFieldName        | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| OutputEventThirdFieldName         | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| OutputRecordset                   | GRecordset Object          | r    |
+-----------------------------------+----------------------------+------+
| OutputStatusFieldName             | String                     | r/w  |
+-----------------------------------+----------------------------+------+
| TwoD                              | Boolean                    | r/w  |
+-----------------------------------+----------------------------+------+
