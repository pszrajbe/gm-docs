# RefSpaceMgr

[RefSpaceMgr]{style="font-weight: bold;"} defines a set of reference
spaces based on a common geodetic datum and a set of

algorithms for transforming coordinate points among the members of that
local set of reference spaces.

[Typelib:]{style="font-weight: bold;"} CCSCSServices    [ProgID:
]{style="font-weight: bold;"}n/a

+---------------------------------------+---------------------+---+
| Properties:                           |                     |   |
+---------------------------------------+---------------------+---+
| GeogSpace                             | Object              | r |
+---------------------------------------+---------------------+---+
| PaperSpace                            | Object              | r |
+---------------------------------------+---------------------+---+
| ProjSpace                             | Object              | r |
+---------------------------------------+---------------------+---+
| UnitFormatSpec                        | Object              | r |
+---------------------------------------+---------------------+---+

 

+---------------------------------+-------------------+
| Methods:                        |                   |
+---------------------------------+-------------------+
| GetMeridianConvergence          | \[in\] Double     |
|                                 | Longitude,\       |
|                                 | \[in\] Double     |
|                                 | Latitude,\        |
|                                 | \[in\] Double     |
|                                 | Height,\          |
|                                 | \[out\] Double    |
|                                 | MeridianConv      |
+---------------------------------+-------------------+
| GetScaleFactors                 | \[in\] Double     |
|                                 | Longitude,\       |
|                                 | \[in\] Double     |
|                                 | Latitude,\        |
|                                 | \[in\] Double     |
|                                 | Height,\          |
|                                 | \[out\] Double\*  |
|                                 | K,\               |
|                                 | \[out\] Double\*  |
|                                 | H,\               |
|                                 | \[out\] Double\*  |
|                                 | S                 |
+---------------------------------+-------------------+
| IsTransformationValid           | \[in\] Long       |
|                                 | InputPointType,\  |
|                                 | \[in\] Long       |
|                                 | InputSpaceID,\    |
|                                 | \[in\] Long       |
|                                 | OutputPointType,\ |
|                                 | \[in\] Long       |
|                                 | OutputSpaceID,\   |
|                                 | \[out\] Boolean   |
|                                 | lpIsValid         |
+---------------------------------+-------------------+
| TransformPoint                  | \[in\] Long       |
|                                 | InputPointType,\  |
|                                 | \[in\] Long       |
|                                 | InputSpaceID,\    |
|                                 | \[in\] Long       |
|                                 | OutputPointType,\ |
|                                 | \[in\] Long       |
|                                 | OutputSpaceID,\   |
|                                 | \[out\] Double    |
|                                 | pX,\              |
|                                 | \[out\] Double    |
|                                 | pY,\              |
|                                 | \[out\] Double pZ |
+---------------------------------+-------------------+
| TransformPoints                 | \[in\] Long       |
|                                 | InputPointType,\  |
|                                 | \[in\] Long       |
|                                 | InputSpaceID,\    |
|                                 | \[in\] Long       |
|                                 | OutputPointType,\ |
|                                 | \[in\] Long       |
|                                 | OutputSpaceID,\   |
|                                 | \[in\] Long       |
|                                 | Count,\           |
|                                 | \[in, out\]       |
|                                 | Variant pPoints   |
+---------------------------------+-------------------+
