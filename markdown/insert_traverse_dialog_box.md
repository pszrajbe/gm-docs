## Insert Traverse Dialog Box {#t131568 .heading2}

Select **Home \> Edit \> Insert \> [Insert
Traverse](inserting_traverses.htm "Inserting Traverses in GeoMedia Professional"){#h131569
.jumptemplate target="_self"}** (GeoMedia Professional) to open this
dialog box, which allows you to enter the input information for placing
a feature through a traverse definition.

### Dialog Box Options {#dialog-box-options .heading3}

**Feature details**

A multi-column grid that displays categories of information (columns)
about the individual traverse leg components (rows) being defined.

**Traverse type**

Select a traverse type from the drop-down list (**Start_Point**,
**Point**, **Line**, **Jump_Line**, **Arc**, or **End**.)

**Input traverse**

In the case of a **Line** type traverse, type the bearing and distances,
or the distance and azimuth values. Once adjustments have been made, the
name of this field changes, and it becomes a read-only display of the
adjusted bearings and distances or coordinates of the **Line/Point** or
**Arc Length** features.

**Calculated traverse**

Displays the corrected values for bearing and distances or coordinates
of the **Line/Point** or **Arc Length** features.

**Component feature class**

Select the component feature class from the list of all writable linear
features from all open connections, reference features, and categories
(optional). The component feature class is the linear feature class that
will be placed for the leg of the traverse corresponding to this row in
the grid.

**Lock**

Click in this field to turn the traverse lock on or off (a checkmark in
the box indicates that the lock is on). When the lock is on, the leg
will not be affected when an adjustment is made. Because an adjustment
can potentially break coincidence with existing map window points,
**Point** and/or **Start_Points** that were entered using the **Use
Map** option will be locked automatically.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} To lock or unlock a traverse, you
must click the **Lock** check box twice.

**Up and Down arrows**

Select to move any highlighted row(s) one row up or down in the grid.

**Primary feature class**

Check to add the traverse to the primary feature class.  When checked,
from the drop-down list, select the primary feature class (area, linear,
or compound) of the feature being digitized from all open connections,
reference features, and categories.  When unchecked, the primary feature
class will be shown as **None**.

**Load**

Click to select a saved ASCII file (*.trv*) to populate the Feature
Details grid with traverse entries.

**Note**  The settings (that is, distance and angular units) as well as
the data from the *.trv* file will be used to populate the **Insert
Traverse** dialog box.

**Save**

Select to save the contents of the grid into an ASCII file (.*trv*). The
legal definition of the traverse will be saved to file. You can recall
the definition later by using **Load**.

**Adjust**

Select to force an area feature to be closed. This will adjust the
unlocked legs of the traverse to close the primary feature. The Bowditch
method is used to calculate the closure. The closure error of the
primary feature must be less than the **Tolerance** value that you have
entered in the **Closing errors** to be acceptable. If the closure error
is less than the **Tolerance** that you specified, the feature will be
adjusted to close, and the adjusted values will be shown in the
**Calculated traverse** field of the Feature Details grid. If the
closure error is greater than the **Tolerance** that you have specified,
an error will be displayed, the feature will not be adjusted, and the
calculated field in the grid will not be updated. You must either
increase the **Tolerance** or correct the definition of the feature such
that it does close within the **Tolerance** value.

**Close Feature**

Select to close the area feature requiring closure. The additional row
with type Line will be created, and the last point is connected to the
first point. This can be used to force closure of an area feature.

**Delete All**

Select to clear all entries from the Feature Details grid.

**Dimension Box**

This box contains fields and options for placing point, line, or arc
traverses. The available fields and the box name change depending on the
type of traverse being placed. Three options are common to all types:
**Use Map**, **Add to Grid**, and **Component feature class**.

**Use Map**

Select to switch to the map window to digitize the current leg. For line
input, this can be used to click on existing lines or points in the map
window to capture their definition into the dialog box for modification
to define the current leg of the traverse. For arc input, this can be
used to click on existing arcs in the map view to capture their
definition into the dialog box for modification to define the current
leg of the traverse. If you want to view the current traverse in the map
view, and perhaps use the windowing commands to modify the view, click
**Use Map**, perform the desired windowing functions, and press \<ESC\>
to return to the **Insert Traverse** dialog box.

**Add to Grid**

Select to place the traverse information you have entered into the
dimension box into the Feature Details grid.

**Update Grid**

When you are editing an existing entry in the grid, the **Add to Grid**
button changes to **Update Grid** to indicate that you are editing an
existing row instead of adding a new row. Click **Update Grid** to
update the traverse information you have entered into the dimension box
into the selected row in the Feature Details grid.

**Component feature class**

Select the linear component feature class to be placed for this leg of
the traverse.  The drop-down list contains all writable linear/compound
features from all the open connections, reference features, and
categories. The component feature class may optionally be placed in
addition to the primary feature.

**Arc dimensions**

Contains fields and options available when placing an **Arc** type
traverse. The required fields are highlighted based on the arc
definition method selected.

**Method**

Select a method for placing the arc: **Arc**, **Delta**, **Chord**, or
**End Point**.

**Arc length**

Required for **Arc** placement.

**Radius**

Required for all arc placement modes.

**Delta**

The **Delta** angle is required for **Delta** placement.

**Tangent dir**

The **Tangent** direction is required for **Arc** and **Delta**
placement. The **Tangent** input field expects the azimuth or bearing of
the tangent line.

**Chord length**

Required for **Chord** placement.

**Chord direction**

Required for **Chord** placement.

**Path**

Required for **Chord** and **End Point** placement.

**Direction**

Required for all arc placement modes.

**Line dimensions**

Contains fields and options available when placing a **Line** or **Jump
Line** type traverse.

**Component feature class**

Select the linear component feature class to be placed for each leg of
the traverse. The component feature class may optionally be placed in
addition to the primary feature class.

**Method**

Select the method of key-in to determine the format of the input
required in the **Distance** and **Direction** fields. The three
available methods are **Distance, bearing**, **Distance, azimuth**, and
**Distance, deflection**. Selection of the **Distance, deflection**
method supports deflection angles by setting the next traverse leg to be
relative to the orientation of the previous leg. This allows placement
of a traverse leg by angle and distance where the angle is relative to
the previous traverse leg, rather than by compass direction.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When using **Insert Traverse**,
precision key-ins from outside of the dialog box are not supported. To
use point input, set the traverse type to Point and use the
**Longitude/Latitude** or **East/North** field on the **Insert
Traverse** dialog box to enter the point position.

**Distance**

Enter the distance value.

**Bearing/Azimuth/Angle**

Enter the direction. The placement method determines the type (bearing,
azimuth, or angle), and the name of this field changes depending on the
placement method chosen. The default format of the direction angle is
taken from the Bearing units setting on the **Units and Formats ([Units
and Formats Tab in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace**
**Coordinate System** dialog box. For bearing, you must specify a
starting direction of N or S (North or South), and then the deviation
angle from that initial direction in the E or W (East or West) direction
(for example, N 45:00:00 E). For azimuth, you must specify an angle
value between 0 and 360 degrees (0º = North; 90º = East; 180º = South;
270º = West). And for deflection, you must specify a distance and angle
value relative to the previous traverse segment. Positive angles
indicate a clockwise deflection from the previous segment, and negative
angles indicate a counterclockwise deflection from the previous segment.

**Point dimensions**

Contains fields and options available when defining the **Start_Point**
of the first **Jump_Line**, **Line** or **Arc** of the traverse as well
as any **Point** used to define the end point of a Line or Jump_Line.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} **Insert Traverse** does not
create point features, only linear and area features.

**Component feature class**

Only applicable for **Line** or **Jump_Line** traverse types created by
using the **Point** traverse type input. Select the component feature
class to be placed for the **Line** or **Jump_line** created by using
the **Point** traverse type. The component feature class may optionally
be placed in addition to the primary feature.

**Method**

Select the method of key in to determine the format of the required
input: **Geographic** (lat/long) or **Projected** (easting/northing).
The default method is **Projected**. The method selected also determines
the labels for the input fields.

**Longitude/Latitude or East/North**

Enter the position for the point in these fields. The input type and the
names of the fields are determined by the input method you have selected
and by the settings on the **Units and Formats** tab of the
**GeoWorkspace** **Coordinate System** dialog box.

**Traverse units**

Displays the unit types. Select an **Angular** or **Linear** unit type
from the drop-down list beside each option. The default type is
determined by the settings on the **Units and Formats** tab.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If the traverse was loaded from a
*.trv* file, the units are taken from the source file rather than those
set on the **Options** dialog box.

**Linear**

Select the units for all linear inputs (that is, when inserting arcs,
Arc Length, Radius, Chord Length). When inserting lines, displays the
default unit of measure as set on the **Units and Formats** tab of the
**GeoWorkspace** **Coordinate System** dialog box. You may change the
unit type by selecting a different type from the drop-down list. The
default unit in this case is the **Projected** unit on the **Units and
Formats** tab.

**Angular**

Select the units for all angular inputs (that is, when inserting arcs,
Delta, Tangent Angle, Chord Angle). When inserting lines, displays the
default unit of measure as set on the **Units and Formats** tab. You may
change the unit type by selecting a different type from the drop-down
list. The default unit in this case is the Bearing unit on the **Units
and Formats** tab.

**Closing errors**

Displays the closure error after you have entered the traverse and
selected **Adjust**.

**Distance**

Displays the distance (length) of the error vector.

**Direction**

Displays the direction of the error vector.

**Perimeter**

Displays the perimeter of the area feature for the currently entered
traverse segments. The perimeter value is the sum of all Line and Arc
distances that make up the area feature; it does not contain any
Jump_line distances leading up to the start of the Line/Arc components.

**Tolerance**

Enter an absolute value tolerance. The tolerance value is compared with
the computed error distance to determine if adjustment computations can
be applied to the unlocked traverse Line and Arc components. If the
closing error distance exceeds the absolute tolerance specified, the
feature will not be adjusted. If this occurs, you will want to review
the traverse data that was input against the source document(s) and make
corrections as needed. If your adjustment tolerance requirements were
too optimistic and the data is correct, you can increase the amount of
acceptable error and select **Adjust** again.

**Display label**

Select to display labels in dynamics in the map view during definition
of the feature. The displayed label will show the bearing or azimuth and
distance of the line. You can choose to have the labels displayed at the
start, the middle, or the end of the traverse legs. These labels will
only be displayed during definition of the traverse to help you define
the traverse correctly. They allow you to quickly determine which leg on
the screen goes with which leg in the grid on the dialog.

**Position**

Select the label position **Start**, **Center**, or **End** for each
traverse leg.

**Apply**

Select to insert the primary and component feature(s) into the database.
If the feature classes are on the legend, the newly created features
will be displayed in the map view. Linear features will be created in
the selected component feature classes. Area or linear features will be
created in the primary feature class selected for that feature.
