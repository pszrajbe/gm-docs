# BaseStorageType Property

### Description

The **BaseStorageType** property sets or gets the base storage bond to a
specified reference space. The base storage can be one of three types as
follows:

Geocentric - The cartesian system with origin at the earth's center. The
X axis increases in magnitude going through the intersection of the
Greenwich prime meridian and equator. The Y axis increases in magnitude
going through the intersection of the 90 degrees East meridian and
equator. The Z axis coincides with the earth's rotational axis and
increases in magnitude towards the North Pole.

Geographic - The system of longitude, latitude, height. Longitude is the
angular measure with respect to the chosen prime meridian; it increases
in magnitude towards the East. Latitude is the angular measure with
respect to the equator; it increases in magnitude towards the North.
Height or elevation is measured with respect to either the surface of
the reference ellipsoid or some other established vertical reference
(such as a geoid model or leveling network), depending upon the vertical
datum. Elevation increases in magnitude towards Up.

Projected -- A system referencing a chosen 2-D projection plane plus
height. The X direction increases in magnitude towards the East, Y
direction increases in magnitude towards the North, and height or
elevation increases in magnitude towards Up. Height is measured with
respect to either the surface of the reference ellipsoid or some other
established vertical reference (such as a geoid model or leveling
network), depending upon the vertical datum.

------------------------------------------------------------------------

**Note:** Deviations from right-handedness for presentation purposes are
handled by the **UnitAndFormatSpec** object. Deviations from
right-handedness in the data storage are handled by the
**StorageToCompMatrix**.

------------------------------------------------------------------------

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**BaseStorageType**

### Elements

**object**

Required. The **CoordSystem** object.

### DataType

Read-write Constant

### Remarks

Changing the value of the **BaseStorageType** property resets the
CoordSystem's storage resolution and storage center parameters. If the
**BaseStorageType** property is specified as either the projected or
geocentric storage type the horizontal resolution is set to 1 meter. If
the **BaseStorageType** property is specified as the geographic storage
type the horizontal resolution is set to 1 degree. For all storage types
the vertical resolution is set to 1 meter and the storage center to (0,
0, 0).

If the **BaseStorageType** property is specified as the geographic
storage type the projection algorithm and parameters of the contained
**RefSpaceMgr** object are set automatically to implement a simple
cylindrical projection. This produces appropriate paper reference space
points.

If the **BaseStorageType** property is specified as the geocentric
storage type the projection algorithm and parameters of the contained
**RefSpaceMgr** object are set automatically to implement a local space
rectangular projection having a latitude of origin at the North Pole, a
longitude of origin of 0 degrees, and an X-axis azimuth angle of 180
degrees. This produces appropriate paper reference space points.

Also, when the **BaseStorageType** property is specified as the
geocentric storage type the **VerticalDatumVal** property of the
**GeogSpace** object contained within the CoordSystem\'s RefSpaceMgr
will be set to specify that the reference ellipsoid is the basis for
height values, for point transformation purposes.

Changing this property after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).
