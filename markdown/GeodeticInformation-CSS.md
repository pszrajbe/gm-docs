#### Geodetic Information {#t285394 .heading4}

A coordinate system provides the mathematical basis for relating the
features in your study area to their real-world positions. The software
supports the following types of coordinate systems:

- A *geographic* coordinate system references a spheroid, expressing
  coordinates as *longitude*, *latitude*, *height*, where *longitude* is
  the angular distance from a prime meridian, *latitude* is the angular
  distance from the equator, and *height* is measured above a known
  reference surface.
- A *projected* coordinate system references a projection plane that has
  a well-know relationship to a spheroid, expressing coordinates as X,Y,
  height, where X normally points east on the plane of the map, Y points
  north at the point chosen for the origin of the map, and height is
  measured above a known reference surface. The X coordinate is called
  *easting*, and the Y coordinate is called *northing*.
- A *geocentric* coordinate system references an earth-centered
  Cartesian system, expressing coordinates as defining the position of a
  specific point with respect to the center of the earth. These
  coordinates are Cartesian (X, Y, Z) where the X axis of the geocentric
  system passes through the intersection of the prime meridian and the
  equator, the Y axis passes through the intersection of the equator
  with 90 degrees East, and the Z axis corresponds with the earth's
  polar axis. The X and Y axes are positive pointing outwards, while the
  Z axis is positive towards the North Pole.

Geographic and projected coordinate systems reference horizontal
position using either longitude, latitude, or X,Y. Vertical position is
referenced in the form of a third coordinate that indicates elevation
above a known reference. All of this software\'s coordinate systems
provide both horizontal and vertical reference information.

Coordinates may be transformed between the geographic, projected, and
geocentric reference spaces. A paper reference space, which is a scaled
representation of the projection plane, is also supported.

Because the shape of the earth\'s surface varies from one geographic
area to another, the software interprets horizontal coordinates with
reference to a network of geodetic control points called the *geodetic
datum*. The horizontal geodetic datum in turn defines the *reference
ellipsoid*, which is the model used to represent the shape of the
earth's surface. Vertical coordinates (elevations) are interpreted with
reference to a network of vertical control or other vertical reference
frame called the *vertical datum*.

![reference_icon](reference_icon.png){#f770312
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} See the [Coordinate System
Information](285404.htm "Projection Algorithms"){#h285615 .jumptemplate
target="_self"} appendix for a list of supported horizontal geodetic
datums, vertical datums, and ellipsoids.

You can review but cannot change ellipsoid parameters unless you select
user-defined (non-standard) datum and ellipsoid types. Then you can type
an equatorial radius value and any other parameter and let the software
calculate the remaining values.

In addition to using predefined horizontal geodetic datums, the software
includes support for custom named geodetic datums using the
*NamedHDatum.ini* configuration file. For more information see the
*\...\\config\\NamedHDatum.ini* file.

For projected coordinate systems, you can define a projection algorithm
and its specific projection parameters or accept the default of
Cylindrical Equirectangular centered at the equator and the prime
meridian.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When the coordinate system type is
geocentric, the projection algorithm is preset to be Local Space
Rectangular with latitude of origin at the North Pole. When the
coordinate system type is geographic, the projection algorithm is preset
to Cylindrical Equirectangular centered at the equator and prime
meridian. For the geocentric and geographic coordinate system types, the
projection algorithm is preset and cannot be changed.

Coordinate systems are heavily data dependent; therefore, you should not
define them arbitrarily. The projection you use in the definition should
be the one that best suits the data.

This software supports the transformation of coordinate data between
different coordinate systems. If the datums are different, the software
automatically builds the appropriate datum transformation for these
datums.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} To customize the datum
transformation, edit the datum-transformation-building algorithm in the
file *C:\\Program Files (x86)\\Hexagon\\GeoMedia
Professional\\Program\\PrivateAssemblies\\Config\\autodt.ini*. See the
[Configuring for Datum
Transformations](ConfiguringforDatumTransformations(GMP,GM,GMV).htm "Configuring for Datum Transformations"){#h286313
.jumptemplate target="_self"} topic.

+--------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                             |
|                                                                                      |
| [Working with Coordinate Systems](285428.htm){target="_self"}                        |
|                                                                                      |
| [Storage Units](286298.htm){target="_self"}                                          |
|                                                                                      |
| [Default Values](286299.htm){target="_self"}                                         |
|                                                                                      |
| [Defining or Editing a Coordinate System                                             |
| File](defining_or_editing_a_coordinate_system_file.htm){target="_self"}              |
|                                                                                      |
| [Creating Coordinate-System Files from Design                                        |
| Files](CreatingCoordinate-SystemFilesfromDesignFiles(GMP,GM).htm){target="_self"}    |
|                                                                                      |
| [Configuring for Datum                                                               |
| Transformations](ConfiguringforDatumTransformations(GMP,GM,GMV).htm){target="_self"} |
+--------------------------------------------------------------------------------------+
