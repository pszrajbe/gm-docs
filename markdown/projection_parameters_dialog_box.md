#### Projection Parameters Dialog Box {#t285387 .heading4}

Specifies the parameters for the selected projection algorithm, such as
projection center and false easting, northing. If no parameters are
available for the selection projection, this dialog box is unavailable.
The gadgets on the **Projection Parameters** dialog box change depending
on the projection algorithm you choose. Some projection algorithms
preset their parameter values. For these projections, the parameter
values may be reviewed but may not be changed.

Dialog Box Options

**Azimuth angle**

The azimuth of the central line for oblique projections. Used to
calculate the location of the line where the cylindrical projection
surface is tangent to the surface of the ellipsoid. For the Laborde,
Oblique Mercator, preset Hungarian (EOV and Oblique Cylindric), and
preset Swiss projections, the azimuth angle is measured at the map
center. The azimuth is expressed in the default azimuth unit and
precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285609
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Azimuth angle at map center**

The azimuth angle of the central line as measured at the map center for
Oblique Mercator projections.  This text box is read-only when the **Two
points** option is selected, in which case the displayed value is based
upon the definition of the central line and the latitude of the map
center point.  When the **Map center and azimuth angle** option has been
selected, this text box is read-write and the coordinates of the map
center and the azimuth angle at the map center are used to define the
central line of the projection.  The azimuth is expressed in the default
azimuth unit and precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Azimuth angle at skew origin**

The azimuth of the central line as measured at the skew origin, which is
approximately the intersection of the central line with the equator.
 The azimuth is expressed in the default azimuth unit and precision set
on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_2
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Central line defined by**

Specify how the oblique central line of the projection will be defined.

**Two points**

Select to define the central line by two points.  When this option is
selected, you must enter the longitude and latitude of each point.

**Map center and azimuth angle**

Select to define the central line by map center and azimuth angle.  When
this option is selected, you must type in the longitude and latitude of
the map center.

**False X**

The X coordinate value assigned to the origin of the projection system
for a set of data. False X (or False easting) and False Y or (False
northing) are constants added to the actual coordinate values for
non-geodetic reasons, such as to avoid negative coordinate values. False
X and False Y values influence only the appearance of the
coordinates\--not their geometry, distortions, accuracy, or usefulness.
 The coordinates are expressed in the default projection unit and
precision as defined on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h286997
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**False X at skew origin**

The X coordinate value assigned to the skew origin of the Rectified Skew
Orthomorphic and Oblique Mercator projections. The skew origin is
approximately the intersection of the central line with the equator.
False X (or False easting) and False Y (or False northing) are constants
added to the actual coordinate values for non-geodetic reasons, such as
to avoid negative coordinate values. False X and False Y values
influence only the appearance of the coordinates\--not their geometry,
distortions, accuracy, or usefulness.  The coordinates are expressed in
the default projection unit and precision as defined on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_3
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**False Y**

The Y coordinate value assigned to the origin of the projection system
for a set of data. False X (or False easting) and False Y (or False
northing) are constants added to the actual coordinate values for
non-geodetic reasons, such as to avoid negative coordinate values. False
X and False Y values influence only the appearance of the
coordinates\--not their geometry, distortions, accuracy, or usefulness.
 The coordinates are expressed in the default projection unit and
precision as defined on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h287000
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**False Y at skew origin**

The Y coordinate value assigned to the skew origin of the Rectified Skew
Orthomorphic and Oblique Mercator projections. The skew origin is
approximately the intersection of the central line with the equator.
False X (or False easting) and False Y (or False northing) are constants
added to the actual coordinate values for non-geodetic reasons, such as
to avoid negative coordinate values. False X and False Y values
influence only the appearance of the coordinates\--not their geometry,
distortions, accuracy, or usefulness.  The coordinates are expressed in
the default projection unit and precision as defined on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_4
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Geometric height of origin**

Allows you to type a value for the geometric height for the projection
origin.  The height is expressed in the default height unit and
precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_5
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Geometric height of point 1**

Allows you to type a value for the geometric height for the first of two
points that will define the X-axis azimuth.  The height is expressed in
the default height unit and precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_6
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Geometric height of point 2**

Allows you to type a value for the geometric height for the second of
two points that will define the X-axis azimuth.  The height is expressed
in the default height unit and precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_7
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Geographic radius of standard circle**

This text box is available when the projection origin is not at a pole.
 It allows you to define the geographic radius of standard circle
projection parameter.  The radius is expressed in the default geographic
unit and precision as defined by the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_8
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.  When you change the geographic radius of standard circle, the
content of the **Scale reduction factor at origin** text box is updated
to reflect the changed projection geometry.

**Hemisphere**

Allows you to select the **Northern** or **Southern** hemisphere.

**Latitude of map center**

Latitude of the geographic point in the area of interest used to locate
the central line for oblique projections which use the skew origin for
the actual projection origin.  The latitude is expressed in the default
geographic unit and precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_9
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Latitude of origin**

The geographic point of the origin of the projection. The
longitude/latitude of the projection origin specifies the geographic
location for the user-defined false easting, northing.  The latitude is
expressed in the default geographic unit and precision set on the
**[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_10
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.  For the Lambert Conformal Conic (1SP) projection algorithm, this
parameter is sometimes referred to as the single standard parallel. For
the Stereographic projection algorithm, when the latitude of origin is
at either pole, the **Latitude of true scale** field is available,
whereas when the latitude of origin is not at either pole, the
**Geographic radius of standard circle** field is available.

**Latitude of points 1 and 2**

The latitude of the two points that define the central line for oblique
projections or that define the X-axis azimuth for the Local Space
Rectangular projection. These text boxes are available when the **Two
points** option for defining the central line or X-axis azimuth has been
selected.  The latitude is expressed in the default geographic unit and
precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_11
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Latitude of true scale**

The latitude where the projection surface is tangent to or secant to the
ellipsoid. It is also the line of true scale.  The latitude is expressed
in the default geographic unit and precision as defined on the **[Units
and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_12
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.  When you change the latitude of true scale, the content of the
**Scale reduction factor at origin** (or **Scale reduction factor at
pole**) field is updated to reflect the changed projection geometry.

For the Stereographic projection, this text box appears when the
projection origin is at a pole.

**Longitude of map center**

Longitude of the geographic point in the area of interest used to locate
the central line for oblique projections which use the skew origin for
the actual projection origin.  The longitude is expressed in the default
geographic unit and precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_13
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Longitude of origin**

The geographic point of the origin of the projection. The
longitude/latitude of the projection origin specifies the geographic
location for the user-defined false easting, northing. The longitude of
this point is used as the central meridian of the projection.  The
longitude is expressed in the default geographic unit and precision set
on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_14
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Longitude of points 1 and 2**

The longitude of the two points that define the central line for oblique
projections or that define the X-axis azimuth for the Local Space
Rectangular projection.  These text boxes are available when the **Two
points** option for defining the central line or X-axis azimuth has been
selected.  The longitude is expressed in the default geographic unit and
precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_15
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Official standard transformed parallel 1**

The first of two standard parallels for Bipolar Oblique Conic Conformal.
 The parallel is expressed in the default geographic unit and precision
set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h287001
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Official standard transformed parallel 2**

The second of two standard parallels for Bipolar Oblique Conic
Conformal.  The parallel is expressed in the default geographic unit and
precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_16
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Scale reduction factor**

The value of the scale factor at a given standard location (which may
vary with the projection); controls the distribution of scale
distortions on the map; and when a value other than 1.0 is used,
geometrically indicates the reduction of the projection surface so that
the surface becomes secant to rather than tangent to the ellipsoid.

**Scale reduction factor along longitude of origin**

The value of the scale factor at a given standard location. The standard
location is anywhere along the meridian passing through the longitude of
origin for British National Grid,Transverse Mercator, Universal
Transverse Mercator, Gauss-Boaga, Gauss Conformal (South Africa),
Gauss-Kruger, HR_HDKS, Japan Plane Rectangular, KKJ, MK_TM, New Zealand
Transverse Mercator, RT 90, SI_TM, and SWEREF 99.

**Scale reduction factor at map center**

The value of the scale factor at a given standard location. The standard
location is the map center for Rectified Skew Orthomorphic and Oblique
Mercator.

**Scale reduction factor at origin**

Define the unitless scale reduction factor that applies at the
projection origin.  For the Stereographic projection, when the origin is
at a pole and you change the scale reduction factor, the content of the
**Latitude of true scale** text box is updated to reflect the changed
projection geometry.  When the projection origin is not at a pole and
you change the scale reduction factor, the content of the **Geographic
radius of standard circle** text box is updated to reflect the changed
projection geometry

**Scale reduction factor at parallels**

The value of the scale factor at a given standard location. The standard
location is anywhere along the standard transformed parallels for
Bipolar Oblique Conic Conformal.

**Scale reduction factor at the pole**

The value of the scale factor at a given standard location. The standard
location is the North Pole for North Polar Stereographic and the South
Pole for South Polar Stereographic.  For these projections, when you
change the scale reduction factor, the content of the **Latitude of true
scale** text box is updated to reflect the changed projection geometry.

**Standard parallel**

The line where the projection surface is tangent to or intersects the
ellipsoid. This is also the line of true scale.  The parallel is
expressed in the default geographic unit and precision set on the
**[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_17
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Standard parallel 1**

The first of two lines where the projection surface is tangent to or
intersects the ellipsoid. These are also the lines of true scale.  The
parallel is expressed in the default geographic unit and precision set
on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_18
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**Standard parallel 2**

The second of two lines where the projection surface is tangent to or
intersects the ellipsoid. These are also the lines of true scale.  The
parallel is expressed in the default geographic unit and precision set
on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_19
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**X-axis azimuth angle**

If the **X-axis azimuth defined by Angle keyin** option is selected,
this option allows you to type in the azimuth of the X-axis of the
projection.  The azimuth is expressed in the default azimuth unit and
precision set on the **[Units and
Formats](units_and_formats_tab.htm "Units and Formats Tab"){#h285610_20
.jumptemplate target="_self"}** tab of the **Coordinate System** dialog
box.

**X-axis azimuth defined by Angle keyin**

Allows you to select to specify that the azimuth of the X-axis of the
projection will be defined by angle keyin.

**X-axis azimuth defined by Two points**

Allows you to select to specify that the azimuth of the X-axis of the
projection will be defined by two points.

**Zone**

Allows you to select a zone number for the Universal Transverse
Mercator, Japan Plane Rectangular, Gauss-Boaga, Gauss Conformal,
Gauss-Kruger, HR_HDKS, and KKJ projection algorithms. Allows you to
select a zone name for the ARC (Equal Arc-second Raster Chart/Map), RT
90, and SWEREF 99 projection algorithms. Changing the Zone value updates
the remaining dialog box fields to reflect the parameter values for the
selected zone. In all cases, Zone is the only active option; the other
fields are read-only. Additionally for the ARC system, zone selection
determines what fields are displayed, where non-polar zones are defined
with the Standard Parallel parameter and polar zones are not.

**Zone name**

Allows you to select the zone name corresponding to the zone number for
State Plane projection algorithms.

**Zone number**

Allows you to select a zone number for State Plane projection
algorithms.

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
| [Geographic Space Tab](geographic_space_tab.htm){target="_self"}      |
|                                                                       |
| [Reference Ellipsoid Parameters Dialog                                |
| Box](reference_ellipsoid_parameters.htm){target="_self"}              |
|                                                                       |
| [Units and Formats Tab](units_and_formats_tab.htm){target="_self"}    |
+-----------------------------------------------------------------------+
