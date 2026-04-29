### Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage {#t130834 .heading3}

When setting a workspace coordinate system, the **Units and Formats**
tab of the **GeoWorkspace** **Coordinate System** dialog box (GeoMedia
Professional and GeoMedia Advantage) allows you to set measurement
options for all commands that involve measuring, for example **Measure
Distance/Area** and **Analyze Geometry**.  It also allows you to control
the way coordinate readout information appears on the **[Precision
Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
.jumptemplate target="_self"}**. When setting the coordinate system of a
feature class, this tab allows you to set the units and formats
parameters on the tab; however, these parameters only have an effect on
this dialog box.  Specific units and formats are not stored for
individual features; only the coordinate system is stored.

The **Analyze Geometry** command also displays this tab to allow you to
override the defaults chosen from the **Home \> Properties and
Information \> GeoWorkspace Coordinate System** command.  In other
contexts, this tab allows the definition of units and precision used on
the command or dialog box that stated the **Define Coordinate System**
set of dialog boxes.  For example, when inserting a cartographic grid,
this tab may be used to define the grid interval units.

When this tab is displayed from the **Measure Distance/Area** command
dialog box, it is displayed in read-write mode with its options set to
enable the display and selection of **Paper (scaled)** measurement
interpretation.  You can then select the appropriate measurement
interpretation, display unit, and display precision.

### Tab Options {#tab-options .heading3}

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
projection method of measurement.  These measurements do not contain any
projection distortions.  **Projected (planar)** is the default setting.

**Paper (scaled)**

This option, when available, specifies that distance/area/azimuth
(bearing) measurements are computed on the paper plane that is scaled in
relation to the projection plane at the current nominal map scale.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This option is available only when
the **Units and Formats** dialog box is displayed with the **Tools \>
Measure Distance/Area** dockable control.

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
**North/South**, **East/West**.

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

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When reached from the **Home \>
Properties and Information \> GeoWorkspace Coordinate System** command,
these options are stored in the GeoWorkspace.
