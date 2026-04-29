# GeometryPlacementService

[GeometryPlacementService]{style="font-weight: bold;"} is a service that
supports the digitizing of new features.

[Typelib:]{style="font-weight: bold;"} PProService [ProgID:
]{style="font-weight: bold;"}PProService.GeometryPlacementService

  ---------------------------------- --------- -----
  Properties:                                   
  Alignment                          Integer   r/w
  Angle                              Double    r/w
  ArcCenterDefined                   Boolean   r
  ArcChordDirection                  Double    r/w
  ArcChordDirectionLocked            Boolean   r/w
  ArcChordLength                     Double    r/w
  ArcChordLengthLocked               Boolean   r/w
  ArcDirection                       Long      r/w
  ArcRadius                          Double    r/w
  ArcRadiusLocked                    Boolean   r/w
  ArcStartRadial                     Double    r/w
  ArcStartRadialLocked               Boolean   r/w
  ArcStartTangent                    Double    r/w
  ArcStartTangentLocked              Boolean   r/w
  ArcSweepAngle                      Double    r/w
  ArcSweepAngleLocked                Boolean   r/w
  AutoPanService                     Object    r/w
  CoincidentDirection                Integer   r/w
  CoincidentOn                       Boolean   r/w
  Complete                           Boolean   r
  Distance                           Double    r/w
  DistanceAlongFeatureDirection      Long      r/w
  ExcludeFromSnap                    Object    w
  IncludeInSnap                      Object    w
  mapview                            Object    r/w
  NumPoints                          Integer   r
  OrientedPointMode                  Integer   r/w
  PlacementMode                      Integer   r/w
  PlacementType                      Integer   r/w
  SegmentByLengthOn                  Boolean   r/w
  SegmentLength                      Double    r/w
  SnapService                        Object    r/w
  Style                              Object    r/w
  TangentOn                          Boolean   r/w
  TemporaryCoincidentDirection       Long      r/w
  TemporaryCoincidentGeometry        Object    r
  TemporaryCoincidentGeometryIndex   Long      r/w
  TemporaryPlacementMode             Long      r/w
  Text                               String    r/w
  Valid                              Boolean   r
  ---------------------------------- --------- -----

 

+:----------------------------------+-----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| AddMapview                        | \[in\] Object mapview,\           |
|                                   | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
| AddPoint                          | \[in\] Double x,\                 |
|                                   | \[in\] Double y,\                 |
|                                   | \[in\] Double z,\                 |
|                                   | \[in\] Integer SnapType,\         |
|                                   | \[in\] Boolean                    |
|                                   | CurrentlyCoincident,\             |
|                                   | \[in\] Object mapview,\           |
|                                   | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
| AppendGeometry                    | \[out\] Object GeometryToAppend,\ |
|                                   | \[out,retval\] Boolean            |
|                                   | ReturnValue                       |
+-----------------------------------+-----------------------------------+
| BeginGeometry                     | \[in\] Object DGMGeometry,\       |
|                                   | \[in\] Object ConcatenationMode,\ |
|                                   | \[in\] Object mapview,\           |
|                                   | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
| ClearGeometry                     | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
| DynamicPoint                      | \[in\] Double x,\                 |
|                                   | \[in\] Double y,\                 |
|                                   | \[in\] Double z,\                 |
|                                   | \[in\] Integer SnapType,\         |
|                                   | \[in\] Boolean                    |
|                                   | CurrentlyCoincident,\             |
|                                   | \[in\] Object mapview,\           |
|                                   | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
| EndGeometry                       | \[in\] Object DGMGeometry,\       |
|                                   | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
| GetGeometry                       | \[in\] Object DGMGeometry,\       |
|                                   | \[out\] Boolean CurrentOnly,\     |
|                                   | \[out,retval\] Long Status        |
+-----------------------------------+-----------------------------------+
| GetLastPoint                      | \[in\] Object Point,\             |
|                                   | \[out\] Boolean Status            |
+-----------------------------------+-----------------------------------+
| PauseGeometry                     | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
| RemoveLastPoint                   | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
| RemoveMapview                     | \[in\] Object mapview,\           |
|                                   | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
| ResumeGeometry                    | \[out\] Integer Status            |
+-----------------------------------+-----------------------------------+
