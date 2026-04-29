# GeogSpace Object

### Description

The **GeogSpace** object specifies and retrieves the horizontal geodetic
datum and vertical datum used to define the geographic reference space
within the **RefSpaceMgr** object. It also defines the reference
ellipsoid that is an important component of the geodetic datum
definition. Properties for the **GeogSpace** object include the
following information about the geographic reference space:

- The horizontal geodetic datum.
- The reference ellipsoid.
- The eccentricity, flattening, flattening inverse, equatorial radius,
  and polar radius of the ellipsoid.
- The vertical datum.

The horizontal geodetic datum may be defined using a standard
(predefined) or named (configurable) geodetic datum. Vertical datum
definition uses a standard (predefined) list.

### Remarks

Setting the geodetic datum to ***csgdUserDefined*** enables selecting
and assigning of an ellipsoid to the **GeogSpace** object. Otherwise,
the ellipsoid and its parameters (such as equatorial radius,
eccentricity, etc.) are preset according to the currently assigned
geodetic datum. With the geodetic datum set to ***csgdUserDefined***,
setting the ellipsoid to ***cseUserDefined*** enables setting of
ellipsoid parameter values. Ellipsoid parameters are preset according to
the currently-assigned ellipsoid if the geodetic datum is set to
***csgdUserDefined*** but the ellipsoid is not set to
***cseUserDefined***.
