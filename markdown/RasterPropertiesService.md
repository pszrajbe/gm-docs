# RasterPropertiesService

[RasterPropertiesService]{style="font-weight: bold;"} is used for
extracting information from an image file and for creating a
transformation matrix.

[Typelib:]{style="font-weight: bold;"} PRaster    [ProgID:
]{style="font-weight: bold;"}GeoMedia.RasterPropertiesService

+-----------------------------------------+----------------+----------+
| Properties:                             |                |          |
+-----------------------------------------+----------------+----------+
| AspectRatio                             | Double         | r        |
+-----------------------------------------+----------------+----------+
| DesignFilename                          | String         | r        |
+-----------------------------------------+----------------+----------+
| Filename                                | String         | r/w      |
+-----------------------------------------+----------------+----------+
| Format                                  | String         | r        |
+-----------------------------------------+----------------+----------+
| NumberOfLines                           | Long           | r        |
+-----------------------------------------+----------------+----------+
| NumberOfOverviews                       | Long           | r        |
+-----------------------------------------+----------------+----------+
| Orientation                             | Long           | r        |
+-----------------------------------------+----------------+----------+
| PixelsPerLine                           | Long           | r        |
+-----------------------------------------+----------------+----------+
| Resolution                              | Long           | r        |
+-----------------------------------------+----------------+----------+
| Type                                    | String         | r        |
+-----------------------------------------+----------------+----------+

 

+-------------------------------------+--------------------+
| Methods:                            |                    |
+-------------------------------------+--------------------+
| GetGeoTieInfo                       | \[out\]Variant     |
|                                     | pvMatrix,\         |
|                                     | \[out\]Variant     |
|                                     | pvPosition,\       |
|                                     | \[out\]Object      |
|                                     | lplpCoordSystem    |
+-------------------------------------+--------------------+
| GetGeoTIFFInfo                      | \[out\]Variant     |
|                                     | pvMatrix,\         |
|                                     | \[out\]Variant     |
|                                     | pvPosition,\       |
|                                     | \[out\]Object      |
|                                     | lplpCoordSystem    |
+-------------------------------------+--------------------+
| GetMatrixByHeaderTransformation     | \[in\]long         |
|                                     | SUperMU,\          |
|                                     | \[in\]long         |
|                                     | PUperSU,\          |
|                                     | \[in\]Double       |
|                                     | conversionFactor,\ |
|                                     | \[out\]Variant     |
|                                     | pvMatrix,\         |
|                                     | \[out\]Variant     |
|                                     | pvRange            |
+-------------------------------------+--------------------+
| GetMatrixByScaleAndOrigin           | \[in\]Double dX1,\ |
|                                     | \[in\]Double dY1,\ |
|                                     | \[in\]Double dX2,\ |
|                                     | \[in\]Double dY2,\ |
|                                     | \[out\]Variant     |
|                                     | pvMatrix,\         |
|                                     | \[out\]Variant     |
|                                     | pvRange            |
+-------------------------------------+--------------------+
| IsFormat                            | \[in\]long         |
|                                     | formatType,\       |
|                                     | \[out\]Integer     |
|                                     | returnVal          |
+-------------------------------------+--------------------+
| IsRowColumnOnRaster                 | \[in\] Long        |
|                                     | rasterRow\         |
|                                     | \[in\] Long        |
|                                     | rasterCol\         |
|                                     | \[out\] Boolean    |
|                                     | bOnRaster          |
+-------------------------------------+--------------------+
