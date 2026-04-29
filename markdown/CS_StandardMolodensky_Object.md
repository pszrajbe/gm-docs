# StandardMolodensky Object

### Description

The **StandardMolodensky** object defines parameters for the Standard
Molodensky datum transformation model. The Standard Molodensky model
defines the transformation between geodetic coordinates of different
datums. The model involves three translations between respective
geocentric systems. This model is an approximation of the
Three-parameter Shift model.

Properties for the **StandardMolodensky** object provide the definition
or retrieval of the following information:

- Forward input space reference ellipsoid
  (ForwardInputSpaceEllipsoidVal, ForwardInputSpaceEllipsoidStr,
  ForwardInputSpaceEquatorialRad and ForwardInputSpaceEccentricity).
- Collection of all available reference ellipsoids (EllipsoidStrings).
- Difference between the equatorial radius of the forward output
  reference ellipsoid and the equatorial radius of the forward input
  reference ellipsoid (DeltaEquatorialRad).
- Difference between the flattening of the forward output reference
  ellipsoid and the flattening of the forward input reference ellipsoid
  (DeltaFlattening).
- Geocentric shifts between the centers of the forward input reference
  ellipsoid and the forward output reference ellipsoid (DeltaX, DeltaY
  and DeltaZ).

### Remarks
