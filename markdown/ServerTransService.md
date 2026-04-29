# ServerTransService

[ServerTransService]{style="font-weight: bold;"} provides methods for
setting up coordinate systems transformations.

[Typelib:]{style="font-weight: bold;"} PClient   [ProgID:
]{style="font-weight: bold;"}GeoMedia.ServerTransService

+-----------------------------------------+--------------------+
| Methods:                                |                    |
+-----------------------------------------+--------------------+
| CreateCSFromServer                      | \[in\] Variant     |
|                                         | CSGuid,\           |
|                                         | \[in\] Object      |
|                                         | Database,\         |
|                                         | \[out\] Object     |
|                                         | CoordSystem        |
+-----------------------------------------+--------------------+
| CreateCSFromGeometryField               | \[in\] Object      |
|                                         | pField,\           |
|                                         | \[out\] Object     |
|                                         | pCoordSys          |
+-----------------------------------------+--------------------+
| CreateSimpleTransFromCSMtoCS            | \[in\] Object      |
|                                         | CoordSystemsMgr,\  |
|                                         | \[in\] Object      |
|                                         | CoordSystem,\      |
|                                         | \[out\] Object     |
|                                         | AltCoordSystemPath |
+-----------------------------------------+--------------------+
| CreateSimpleTransFromCSMtoCSF           | \[in\] Object      |
|                                         | CoordSystemsMgr,\  |
|                                         | \[in\] String      |
|                                         | CoordSystemFile,\  |
|                                         | \[out\] Object     |
|                                         | AltCoordSystemPath |
+-----------------------------------------+--------------------+
| CreateSimpleTransFromCSMtoGeometryField | \[in\] Object      |
|                                         | CoordSystemsMgr,\  |
|                                         | \[in\] Object      |
|                                         | GField,\           |
|                                         | \[out\] Object     |
|                                         | AltCoordSystemPath |
+-----------------------------------------+--------------------+
| CreateSimpleTransFromCSMtoServer        | \[in\] Object      |
|                                         | CoordSystemsMgr,\  |
|                                         | \[in\] Variant     |
|                                         | CSGuid,\           |
|                                         | \[in\] Object      |
|                                         | Database,\         |
|                                         | \[out\] Object     |
|                                         | CSMtoServerTrans   |
+-----------------------------------------+--------------------+
| CreateSimpleTransFromServertoServer     | \[in\] Object      |
|                                         | CoordSystemsMgr,\  |
|                                         | \[in\] Variant     |
|                                         | FirstCSGuid,\      |
|                                         | \[in\] Object      |
|                                         | FirstDatabase,\    |
|                                         | \[in\] Variant     |
|                                         | SecondCSGuid,\     |
|                                         | \[in\] Object      |
|                                         | SecondDatabase     |
+-----------------------------------------+--------------------+
| GetTransFromCSMtoServer                 | \[in\] Object      |
|                                         | CoordSystemsMgr,\  |
|                                         | \[in\] Variant     |
|                                         | CSGuid,\           |
|                                         | \[out\] Object     |
|                                         | CSMtoServerTrans   |
+-----------------------------------------+--------------------+
| TransformGeometry                       | \[in\] Object      |
|                                         | Geometry,\         |
|                                         | \[in\] Object      |
|                                         | Transformation,\   |
|                                         | \[in\] Long        |
|                                         | Direction          |
+-----------------------------------------+--------------------+
