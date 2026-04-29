# MeasurementService Object

### Description

The **MeasurementService** object provides the automation for
calculating the area, length, perimeter, and forward and back azimuths
of a geometry object. Before performing the calculations a
**CoordSystem** object, the reference space, and the geometry object for
which the calculations are made must be specified, and an indication
must be given regarding whether or not the calculations should be
restricted to being two-dimensional. The measurements are returned by
referencing the applicable property or executing a method.

The **MeasurementService** object provides one method. This method
computes a new point a distance and azimuth away from another point.

Properties for the **MeasurementService** object provide the following
controls and information for a measured geometry object:

- Specify the coordinate system and reference space in which to perform
  measurements, the geometry object to measure, and whether or not the
  calculations should be restricted to two dimensions.
- Return the area, length, perimeter, forward azimuth, and back azimuth
  of the geometry object.

### Remarks

The calculations that can be performed depend on the type of geometry
object being measured. For example, the area of a line or a point is not
calculated. Therefore, referencing the **Area** property for either of
these geometry objects returns a calculation of zero.
