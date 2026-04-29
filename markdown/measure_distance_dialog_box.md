## Measure Distance/Area Dialog Box {#t131264 .heading2}

Select **Home \> Measure \> Measure Distance/Area** to open this dialog
box and to measure the distances, elevations, and slopes between points
or the perimeter and area of a polygon that you specify by clicking in
the map window.

### Dialog Box Options {#dialog-box-options .heading3}

**Interpretation**

Displays the chosen measurement interpretation (**True**, **Projected**,
or **Paper**).  This is a read-only text box.

**Units and Formats**

Select to open the **Units and Formats ([Units and Formats Tab in
GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
System** dialog box (when accessed this way, the dialog box title
appears as **Units and Formats**).  Use this dialog box to select the
appropriate measurement interpretation, display unit, and display
precision.  When **Paper (scaled)** measurement interpretation is used,
the selections (unit and precision) for the **Paper Distance**, **Paper
Height**, and **Paper Area** unit types will apply to the display of
distances by the command. Otherwise, the selections for the
**Distance**, **Height**, and **Area** unit types will apply. Selections
made on this dialog box are stored separately from and will override
selections made when the dialog box is displayed from the **View \>
GeoWorkspace Coordinate System** command.

**Method**

A drop-down list in which the command displays two measurement methods:
**Linear** (the default) using a linear point-to-point cumulative
calculation using either 2D or 3D points (based on the state of the
**Measure in 3D** check box), and **Area** using a closed polygon to
calculate the square units of total planar area and perimeter (using
either 2D or 3D points, based on the state of the **Measure in 3D**
check box).

**Total**

A read-only field in which the command displays the total length of all
selected points. When **True** or **Projected** measurement
interpretation has been chosen, the value is displayed in the chosen
unit and precision for the **Distance** unit type.  When **Paper**
measurement interpretation has been chosen, the value is displayed in
the chosen unit and precision for the **Paper Distance** unit type. The
unit is displayed at the right side of the text box. This area is
read-only.

**Elevation delta**

A read-only field in which the command displays the elevation (Z)
difference between the first and last points entered. When **True** or
**Projected** measurement interpretation has been chosen, the value is
displayed in the chosen unit and precision for the **Height** unit type.
When **Paper** measurement interpretation has been chosen, the value is
displayed in the chosen unit and precision for the **Paper Height** unit
type. The unit is displayed at the right side of the text box. This
field is only active when the selected measurement method is **Linear**
(with the **Measure in 3D** box checked).

**Slope**

A read-only field in which the command displays the slope value
calculated using the first and last points entered. This field is only
active when the selected measurement method is Linear (with the
**Measure in 3D** box checked). The slope is displayed in the chosen
unit and precision for the Angle unit type. The unit is displayed at the
right side of the text box.

**Perimeter**

A read-only field in which the command displays the perimeter of the
area polygon being drawn. When **True** or **Projected** measurement
interpretation has been chosen, the value is displayed in the chosen
unit and precision for the **Distance** unit type. When **Paper**
measurement interpretation has been chosen, the value is displayed in
the chosen unit and precision for the **Paper Distance** unit type. The
unit is displayed at the right side of the text box.

**Area (planar)**

A read-only field in which the command displays the cumulative planar
area between all data points entered since command invocation or the
last reset (mouse right-click). When **True** or **Projected**
measurement interpretation has been chosen, the value is displayed in
the chosen unit and precision for the **Area** unit type. When **Paper**
measurement interpretation has been chosen, the value is displayed in
the chosen unit and precision for the **Paper Area** unit type. The unit
is displayed at the right side of the text box.

**Measure in 3D**

This check box option lets you take 3D measurements. When this check box
is checked, the **Total** text box, **Perimeter** text box, and the
associated labels shown in the map window will all represent 3D
measurement values. If not checked, the measurement values are performed
in 2D. By default, the check box is unchecked.

Note that the 3D measurement has relevance only when you snap to the
points on the geometry feature (with Z values) or inputs points with z
values using the **Precision Coordinates** control.

**Graphic Results Displayed in the Map Window**

This visual display within the map window for linear measurements
includes displaying the current distance value as an always upright,
dynamic text label at the current cursor location, and a dynamic line
that is drawn from the last entered point to the current cursor
location. When a new segment is completed, the distance value is stored
as a fixed text label that is positioned adjacent to and at the center
of the segment. For area measurements, a dynamic text value is displayed
at the center of the measurement polygon for the total planar area value
and at the cursor displaying the total perimeter value. The dynamic
segments depict a closed polygon after two or more points are entered.
Also note that when in dynamics, users will not be able to create a
geometry that is an invalid area by clicking, but because they are in
dynamics, the boundaries can cross, resulting in an invalid area. In
this case, the area calculation is ignored, the value for the area
calculation becomes an empty string, and the **Area (planar)** text box
displays **Invalid Area**.

The current distance value is the distance from the last data point to
the current cursor location -- or for area measurements, the total is
displayed as perimeter and planar area values. When **True** or
**Projected** measurement interpretation has been chosen, the values are
displayed in the chosen unit and precision for the **Distance** and
**Area** unit types. When **Paper** measurement interpretation has been
chosen, the values are displayed in the chosen unit and precision for
the **Paper Distance** and **Paper Area** unit types.
