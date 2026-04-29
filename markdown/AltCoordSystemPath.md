# AltCoordSystemPath

[AltCoordSystemPath]{style="font-weight: bold;"} contains a chain of
transformations to an alternate CoordSystem object.

[Typelib:]{style="font-weight: bold;"} CCSCSServices   
[ProgID:]{style="font-weight: bold;"} n/a

+------------------------------------+-----------------------+---------+
| Properties:                        |                       |         |
+------------------------------------+-----------------------+---------+
| Links                              | Object                | r       |
+------------------------------------+-----------------------+---------+
| TransLinks                         | Object                | r       |
+------------------------------------+-----------------------+---------+

 

+---------------------------------+------------------------------------+
| Methods:                        |                                    |
+---------------------------------+------------------------------------+
| IsTransformationValid           | \[in\] Long InputPointType,\       |
|                                 | \[in\] Long InputSpaceID,\         |
|                                 | \[in\] Long OutputPointType,\      |
|                                 | \[in\] Long OutputSpaceID,\        |
|                                 | \[out\]Boolean lpIsValid           |
+---------------------------------+------------------------------------+
| RecomputeInternalPaths          |                                    |
+---------------------------------+------------------------------------+
| TransformPoint                  | \[in\] Long InputPointType,\       |
|                                 | \[in\] Long InputSpaceID,\         |
|                                 | \[in\] Long OutputPointType,\      |
|                                 | \[in\] Long OutputSpaceID,\        |
|                                 | \[out\] Double lpX,\               |
|                                 | \[out\] Double lpY,\               |
|                                 | \[out\] Double lpZ                 |
+---------------------------------+------------------------------------+
| TransformPoints                 | \[in\] Long InputPointType,\       |
|                                 | \[in\] Long InputSpaceID,\         |
|                                 | \[in\] Long OutputPointType,\      |
|                                 | \[in\] Long OutputSpaceID,\        |
|                                 | \[in\] Long Count,\                |
|                                 | \[in, out\] Variant lpPoints       |
+---------------------------------+------------------------------------+

[AltCoordSystemPaths]{style="font-weight: bold;"} is a collection of
AltCoordSystemPath objects

+---------------------------------------+--------------------+---------+
| Properties:                           |                    |         |
+---------------------------------------+--------------------+---------+
| Count                                 | Long               | r       |
+---------------------------------------+--------------------+---------+

 

+--------------------------+---------+
| **Methods:**             |         |
+--------------------------+---------+
| Add                      | \[in\]  |
|                          | String  |
|                          | Name    |
+--------------------------+---------+
| Delete                   | \[in\]  |
|                          | String  |
|                          | Name    |
+--------------------------+---------+
| Item                     | \[in\]  |
|                          | Variant |
|                          | vIndex  |
+--------------------------+---------+
