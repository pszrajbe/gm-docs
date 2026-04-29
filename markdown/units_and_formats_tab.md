#### Units and Formats Tab {#t285391 .heading4}

Allows you to set values for measurement units and options and for
options that control the presentation of coordinates. Applications may
use these settings within commands that perform measurement or that
display or accept formatted coordinate values.

Tab Options

**Default units and precision**

These options apply to each coordinate type. The type chosen and then
the applicable unit and precision may be selected.

**Type**

Specifies the coordinate type for which default units and precision are
set. Each unit type used by the software is listed. When the software
outputs values of the specified unit type, those values, by default,
will be displayed using the units and precision specified here. Some
commands allow you to override these defaults.

**Unit**

Displays the linear, areal, or angular unit of measure. The choices vary
with the unit type.

**Precision**

Defines the number of decimal places of precision in the coordinate
readout or applicable measurement commands. A separate precision may be
specified for each unit type.

**Measurement interpretation**

Specifies how Earth curvature and nominal map scale are accounted for in
measurements and coordinate calculations.

**True (spheroidal)**

Specifies that ground measurements should take into account Earth
curvature when calculating distance/area/azimuth (bearing) measurements
and coordinate calculations. This method is also referred to as the
geographic method of measurement.  These measurements do not contain any
projection distortions.

**Projected (planar)**

Specifies that ground measurements should not take into account Earth
curvature when calculating distance/area/azimuth (bearing) measurements
and coordinate calculations. This method is also referred to as the
projection method of measurement.  These measurements are affected by
projection distortions.  **Projected (planar)** is the default setting.

**Paper (scaled)**

This option, when available, specifies that distance/area/azimuth
(bearing) measurements are computed on the paper plane that is scaled in
relation to the projection plane at the current nominal map scale.

**Example**

The picture box shows an example of the active measurement method.

**Geographic coordinate format**

**Axis order**

Specifies the order of latitude and longitude coordinate readouts. These
options apply if the coordinate type has been set to Geographic.  The
choices for axis ordering are **Longitude/Latitude** and
**Latitude/Longitude**.

**Positive axes**

Specifies the positive direction of the two axes.  The choices are
dependent upon the axis order.

**Projection coordinate format**

**Axis order**

Specifies the ordering of projection east/west and north/south values.
 The choices for axis ordering are **East/West,North/South** and
**North/South**,**East/West**.

**Positive axes**

Specifies the positive direction of the two axes.  For example,
**+East**, **+North** indicates that the first coordinate of the pair is
positive along the East axis, and that the second coordinate is positive
along the North axis. Similarly, **+East**, **+South** indicates that
the first coordinate of the pair is positive along the East axis, but
that the second coordinate is positive along the South axis. In this
case, the positive second value would be "down" instead of "up". This
option applies to the Projection coordinate type. The order selection
choices are dependent upon the axis order.

**Azimuth settings**

Specifies the direction and starting point when setting and displaying
azimuths. An azimuth is a way of specifying an angle by measuring either
clockwise or counter-clockwise from 0 to 360 degrees. For example, using
West as your starting point and going clockwise 90 degrees would give
you due North. These options apply to the distance and azimuth readouts
and keyins.

**Direction**

Specifies the direction to use when setting and displaying azimuths.
Select clockwise or counterclockwise.

**Start from**

Specifies the direction to use as a starting point when setting and
displaying azimuths. Select **North**, **South**, **East**, or **West**.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Coordinate System Definition Dialog Box](285427.htm){target="_self"} |
|                                                                       |
| [General                                                              |
| Tab](general_tab_(define_coordinate_system_file).htm){target="_self"} |
|                                                                       |
| [Storage Space Tab](storage_space_tab.htm){target="_self"}            |
|                                                                       |
| [Projection Space Tab](projection_space_tab.htm){target="_self"}      |
|                                                                       |
| [Projection Parameters Dialog                                         |
| Box](projection_parameters_dialog_box.htm){target="_self"}            |
|                                                                       |
| [Geographic Space Tab](geographic_space_tab.htm){target="_self"}      |
|                                                                       |
| [Reference Ellipsoid Parameters Dialog                                |
| Box](reference_ellipsoid_parameters.htm){target="_self"}              |
+-----------------------------------------------------------------------+
