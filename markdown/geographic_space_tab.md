#### Geographic Space Tab {#t285432 .heading4}

Allows you to select horizontal and vertical datums and to review or
select the associated reference ellipsoid. It also allows you to review
or to define parameters associated with the selected ellipsoid. Standard
ellipsoids are linked to a predefined spheroid model.

Tab Options

**Geodetic datum**

Allows you to define the horizontal [![](arrowright.gif){#i130845
.expandicon border="0"}geodetic
datum](javascript:toggleBlock('130845') "geodetic datum"){#h130845
.expandingblocktemplate target="_self"} for the coordinate system. For
the ARC (Equal Arc-second Raster Chart/Map), British National Grid,
Budapest Stereographic, EOV, the three Hungarian Oblique Cylindric
systems, HR_HDKS, both Japan Plane Rectangular systems, KKJ, MK_TM, the
New Brunswick Stereographic (ATS77) system, New Zealand Map Grid, New
Zealand Transverse Mercator, RC Jubail Plant Grid, RD (Amersfoort), RT
90, SI_TM, Spherical Mercator for Visualization, State Plane 1927,
SWEREF 99, and both Switzerland LV systems, the geodetic datum is preset
and cannot be changed. For the State Plane 1983 projection algorithm,
the datum is preset to the North American 1983 datum and may be changed
only to the North American 1983 - HARN datum, to the NAD83(NSRS2007)
datum, or to the NAD83(NSRS 2011) datum. For the New Brunswick
Stereographic (NAD83) system, the datum is preset to the North American
1983 datum and may be changed only to the NAD83(CSRS) datum. For the
Gauss-Boaga projection algorithm, the datum is preset to the Rome 1940
datum and may be changed only to the Monte Mario datum. An exception for
these preset systems is that a named datum may be used with them
provided that its base standard datum is the appropriate preset datum.
 When you select a geodetic datum, the associated reference ellipsoid
appears in the **Reference ellipsoid** box.

::: {#d130845 .expandingblock style="display:none"}
Precise location of the ellipsoid relative to the earth\'s surface and a
network of control points (geodetic control). This definition usually
includes the origin point of the ellipsoid, its orientation, and the
radius and eccentricity of the ellipsoid.
:::

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The drop-down list contains all of
the standard (predefined) and named (configurable) geodetic datums
available on the system.  Named horizontal geodetic datums are defined
in the file *C:\\Program Files (x86)\\Hexagon\\GeoMedia
Professional\\Program\\PrivateAssemblies\\ConfigNamedHDatum.ini.*

**Reference ellipsoid**

Displays the reference ellipsoid associated with the geodetic datum you
selected. You can change the ellipsoid only if the geodetic datum is set
to user-defined (non-standard).  The selection upon initial display is
based upon the ellipsoid of the given coordinate system.

**Ellipsoid Parameters**

Opens the **[Reference Ellipsoid
Parameters](reference_ellipsoid_parameters.htm "Reference Ellipsoid Parameters Dialog Box"){#h285608
.jumptemplate target="_self"}** dialog box. This dialog box allows you
to review the parameters for the ellipsoid. Default parameter values are
supplied per datum and ellipsoid selection. You may change the ellipsoid
parameters only if the ellipsoid is set to user-defined (non-standard).

**Vertical datum**

Allows you to define the vertical datum. For the RC Jubail Plant Grid
system the vertical datum is preset and cannot be changed.  The
selection in the drop-down list upon initial display is based on the
vertical datum string property of the given coordinate system.

**Vertical datum reference**

This read-only field allows you to review the reference of the vertical
datum.  This information comes from the coordinate system being defined
and is presented as a string.  The three possible string values are
**Geoid (orthometric)**, **Ellipsoid (geometric)**, and
**Unspecified**. The vertical datum reference is derived from the
vertical datum selection.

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
| [Reference Ellipsoid Parameters Dialog                                |
| Box](reference_ellipsoid_parameters.htm){target="_self"}              |
|                                                                       |
| [Units and Formats Tab](units_and_formats_tab.htm){target="_self"}    |
+-----------------------------------------------------------------------+
