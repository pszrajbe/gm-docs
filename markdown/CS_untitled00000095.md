# CSPoint Constants

### Description

The **CSPointConstants** enumeration is used with the
**TransformPoint**, **TransformPoints**, and **IsTransformationValid**
methods as the list of possibly valid point types for these methods of
transformation-capable objects. The transformation-capable objects are
the **AltCoordSystemPath**, **CoordSystem**, **DatumTransformation**,
**LeastSquares**, and **RefSpaceMgr** objects. The validity of a
particular point type as either input to or output from a transformation
depends upon the configuration of the object.

### Remarks

Because a **RefSpaceMgr** object usually exists contained within a
**CoordSystem** object, the point transformation methods of a
**RefSpaceMgr** object are not normally invoked by Automation users.

  --------------- ----------- --------------------------------------------------------- ----------------------------
  **Constant**    **Value**   **Meaning**                                               **Computation base units**
  ***cspENU***    0           East, North, Unknown height type                          meters, meters, meters
  ***cspENO***    1           East, North, Orthometric height                           meters, meters, meters
  ***cspENG***    2           East, North, Geometric height                             meters, meters, meters
  ***cspLLU***    3           Longitude, Latitude, Unknown height type                  radians, radians, meters
  ***cspLLO***    4           Longitude, Latitude, Orthometric height                   radians, radians, meters
  ***cspLLG***    5           Longitude, Latitude, Geometric height                     radians, radians, meters
  ***cspPAPU***   6           Paper X, Paper Y, Paper scaled height of unknown type     meters, meters, meters
  ***cspPAPO***   7           Paper X, Paper Y, Paper scaled orthometric height         meters, meters, meters
  ***cspPAPG***   8           Paper X, Paper Y, Paper scaled geometric height           meters, meters, meters
  ***cspXYZU***   9           Geocentric X, Y, Z produced from height of unknown type   meters, meters, meters
  ***cspXYZO***   10          Geocentric X, Y, Z produced from orthometric height       meters, meters, meters
  ***cspXYZG***   11          Geocentric X, Y, Z produced from geometric height         meters, meters, meters
  ***cspUOR***    12          Storage space coordinate                                  depends on storage space
  --------------- ----------- --------------------------------------------------------- ----------------------------
