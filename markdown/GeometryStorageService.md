# GeometryStorageService

[GeometryStorageService]{style="font-weight: bold;"} performs the
conversions between geometry blobs and geometry objects.

[Typelib:]{style="font-weight: bold;"} PClient [ProgID:
]{style="font-weight: bold;"}GeoMedia.GeometryStorageService

+-----------------------------------+-----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| GeometryToStorage                 | \[in\] Object geometry,\          |
|                                   | \[out\] Variant chunk             |
+-----------------------------------+-----------------------------------+
| GetGeometry                       | \[in\] Object field,\             |
|                                   | \[out\] Object geometry           |
+-----------------------------------+-----------------------------------+
| SetGeometry                       | \[in\] Object field,\             |
|                                   | \[in\] Object geometry            |
+-----------------------------------+-----------------------------------+
| StorageToGeometry                 | \[in\] Variant chunk,\            |
|                                   | \[out\] Object geometry           |
+-----------------------------------+-----------------------------------+
