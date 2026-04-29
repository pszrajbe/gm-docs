## General Tab (Coordinate System Properties) {#t130813 .heading2}

Allows you to define the type of the coordinate system and to optionally
provide a name and a description.

### Dialog Box Options {#dialog-box-options .heading3}

**Coordinate system type**

Allows you to select the type of the coordinate system.  For a
coordinate system that describes a physical storage (such as a warehouse
feature class or the model space of imagery), the coordinate system type
defines the base storage type for the data.  For other coordinate
systems (such as one describing a displayed view) the coordinate system
type indicates the essence and predominant usage of the coordinate
system (for example, a coordinate system for a map view display defines
distortion characteristics which may be noticed in the map view
display).

**Geographic**

Expresses coordinates as [![](arrowright.gif){#i130814 .expandicon
border="0"}longitude](javascript:toggleBlock('130814') "longitude"){#h130814
.expandingblocktemplate target="_self"} , [![](arrowright.gif){#i130816
.expandicon
border="0"}latitude](javascript:toggleBlock('130816') "latitude"){#h130816
.expandingblocktemplate target="_self"} , and height.

::: {#d130816 .expandingblock style="display:none"}
The Y coordinate (parallel) in a geographic coordinate system. Latitude
is typically measured in degrees, minutes, and seconds from the equator.
:::

::: {#d130814 .expandingblock style="display:none"}
The X coordinate (meridian) in a geographic coordinate system. Longitude
is typically measured in degrees, minutes, and seconds from the central
or zero meridian.
:::

**Projection**

Expresses coordinates as X, Y, height.  X normally points east on the
plane of the map, and Y normally points north at the point chosen for
the map's origin. The X coordinate is called
[![](arrowright.gif){#i130818 .expandicon
border="0"}easting](javascript:toggleBlock('130818') "easting,northing"){#h130818
.expandingblocktemplate target="_self"} ; the Y,
[![](arrowright.gif){#i130818_2 .expandicon
border="0"}northing](javascript:toggleBlock('130818_2') "easting,northing"){#h130818_2
.expandingblocktemplate target="_self"} . Projected
[![](arrowright.gif){#i130810 .expandicon border="0"}coordinate
systems](javascript:toggleBlock('130810') "coordinate system"){#h130810
.expandingblocktemplate target="_self"} differ in how they represent the
curved surface of the earth on the flat surface of a map.

::: {#d130810 .expandingblock style="display:none"}
A system of intersecting coordinate lines\--meridians and parallels\--on
a flat surface on which features from the curved surface of the earth
are mapped and used to measure spatial location.
:::

::: {#d130818_2 .expandingblock style="display:none"}
Unscaled X and Y mapping coordinates in the same units of measurement as
ground measurements, such as kilometers, meters, centimeters, kilofeet,
feet, inches, miles, or survey feet.
:::

::: {#d130818 .expandingblock style="display:none"}
Unscaled X and Y mapping coordinates in the same units of measurement as
ground measurements, such as kilometers, meters, centimeters, kilofeet,
feet, inches, miles, or survey feet.
:::

**Geocentric**

Expresses coordinates as defining the position of a specific point with
respect to the center of the earth.  These coordinates are Cartesian (X,
Y,  Z) where the X axis of the geocentric system passes through the
intersection of the prime meridian and the equator, the Y axis passes
through the intersection of the equator with 90 degrees East, and the Z
axis corresponds with the earth\'s polar axis.  The X and Y axes are
positive pointing outwards, while the Z axis is positive towards the
North Pole.

**Optional information**

**Name**

Enter the name of the coordinate system being defined.  The name is
limited to 100 characters in length.

**Description**

Enter a description for the coordinate system being defined.  The
description is limited to 255 characters in length.
