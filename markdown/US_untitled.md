**USTPoint Constants**

### Description

The **USTPointConstants** enumeration is used with the
**TransformPoints** and **IsTransformationValid** methods as the list of
possibly valid point types for these methods of user-supplied
transformation objects. The validity of a particular point type as
either input to or output from a transformation depends upon the
configuration of the object.

### Remarks

The ***ustStorage***, ***ustPAPU***, ***ustPAPO***, and ***ustPAPG***
values are typically not used by objects which perform datum
transformations. Although the initial use of user-supplied
transformation objects by GeoMedia is limited to datum transformation,
these values are included in the enumeration for possible future use in
other contexts.

  ------------------ ----------- --------------------------------------------------------- ----------------------------
  **Constant**       **Value**   **Meaning**                                               **Computation base units**
  ***ustENU***       0           East, North, Unknown height type                          meters, meters, meters
  ***ustENO***       1           East, North, Orthometric height                           meters, meters, meters
  ***ustENG***       2           East, North, Geometric height                             meters, meters, meters
  ***ustLLU***       3           Longitude, Latitude, Unknown height type                  radians, radians, meters
  ***ustLLO***       4           Longitude, Latitude, Orthometric height                   radians, radians, meters
  ***ustLLG***       5           Longitude, Latitude, Geometric height                     radians, radians, meters
  ***ustPAPU***      6           Paper X, Paper Y, Paper scaled height of unknown type     meters, meters, meters
  ***ustPAPO***      7           Paper X, Paper Y, Paper scaled orthometric height         meters, meters, meters
  ***ustPAPG***      8           Paper X, Paper Y, Paper scaled geometric height           meters, meters, meters
  ***ustXYZU***      9           Geocentric X, Y, Z produced from height of unknown type   meters, meters, meters
  ***ustXYZO***      10          Geocentric X, Y, Z produced from orthometric height       meters, meters, meters
  ***ustXYZG***      11          Geocentric X, Y, Z produced from geometric height         meters, meters, meters
  ***ustStorage***   12          Storage space coordinate                                  depends on storage space
  ------------------ ----------- --------------------------------------------------------- ----------------------------
