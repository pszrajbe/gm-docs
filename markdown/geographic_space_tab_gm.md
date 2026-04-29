## Geographic Space Tab {#t130844 .heading2}

Allows you to select horizontal and vertical datums and to review or
select the associated reference ellipsoid. It also allows you to review
or to define parameters associated with the selected ellipsoid. Standard
ellipsoids are linked to a predefined spheroid model.

### Dialog Box Options {#dialog-box-options .heading3}

**Geodetic datum**

Allows you to define the horizontal [![](arrowright.gif){#i130845
.expandicon border="0"}geodetic
datum](javascript:toggleBlock('130845') "geodetic datum"){#h130845
.expandingblocktemplate target="_self"} for the coordinate system. For
the British National Grid, Budapest Stereographic, EOV, the three
Hungarian Oblique Cylindric systems, HR_HDKS, both Japan Plane
Rectangular systems, KKJ, MK_TM, both New Brunswick Stereographic
systems, New Zealand Map Grid, New Zealand Transverse Mercator, RD
(Amersfoort), RT 90, SI_TM, State Plane 1927, SWEREF 99, both
Switzerland LV systems, and the Spherical Mercator for Visualization
system, the geodetic datum is preset and cannot be changed. For the
State Plane 1983 projection algorithm, the datum is preset to the North
American 1983 datum and may be changed only to the North American 1983 -
HARN datum. For the Gauss-Boaga projection algorithm, the datum is
preset to the Rome 1940 datum and may be changed only to the Monte Mario
datum. An exception for these preset systems is that a named datum may
be used with them provided that its base standard datum is the
appropriate preset datum.  When you select a geodetic datum, the
associated reference ellipsoid appears in the **Reference Ellipsoid**
box.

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
in the file *..\\cssruntm\\cfg\\NamedHDatum.ini*.

**Reference ellipsoid**

Displays the reference ellipsoid associated with the geodetic datum you
selected. You can change the ellipsoid only if the geodetic datum is set
to user-defined (non-standard).  The selection upon initial display is
based upon the ellipsoid of the given coordinate system.

**Ellipsoid Parameters**

Opens the **[Reference Ellipsoid
Parameters](reference_ellipsoid_parameters_gm.htm "Reference Ellipsoid Parameters Dialog Box"){#h130847
.jumptemplate target="_self"}** dialog box. This dialog box allows you
to review the parameters for the ellipsoid. Default parameter values are
supplied per datum and ellipsoid selection. You may change the ellipsoid
parameters only if the ellipsoid is set to user-defined (non-standard).

**Vertical Datum**

Allows you to define the vertical datum.  The selection in the drop-down
list upon initial display is based on the vertical datum string property
of the given coordinate system.

**Vertical Datum Reference**

This read-only field allows you to review the reference of the vertical
datum.  This information comes from the coordinate system being defined
and is presented as a string.  The three possible string values are
**Geoid (orthometric)**, **Ellipsoid (geometric)**, and
**Unspecified**. The vertical datum reference is derived from the
vertical datum selection.
