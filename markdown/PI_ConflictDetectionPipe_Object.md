# ConflictDetectionPipe Object

### Description

The ConflictDetectionPipe receives an input recordset containing
geometries for which geometry conflicts will be detected.

The pipe produces an output recordset containing one additional
field---a Boolean status field---that indicates the existence or absence
of geometry conflicts.

The determination of whether two geometry objects conflict is based on
the spatial touch operator.

### Remarks
