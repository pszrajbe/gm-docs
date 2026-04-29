## Using the Distance and Direction Construction Aid {#t130959 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command. The **Distance and Direction** construction aid allows you
to construct a point at the specified distance and direction from the
last point of input geometry supplied by the controlling placement or
editing command. After the point is placed, the construction aid returns
you to the command from which it was started so that you can continue
your placement or editing workflow.  

With **Distance and Direction**, you specify a distance value and a
direction value using the **[Distance and
Direction](distance_and_direction_dockable_control.htm "Distance and Direction Dockable Control"){#h130960
.jumptemplate target="_self"}** dockable control, and then the
construction aid places a point at the specified distance and direction
from the last point. If the command in use only supplies one point (for
example when only one point has been digitized in **Insert Feature** or
you are editing a vertex in **Edit Geometry**), you can specify the
direction in one of two ways, as an azimuth or as a bearing. However, if
the command supplies a geometry that contains at least two points (for
example, two or more points have been digitized with **Insert
Feature**), you can also specify the direction by a deflection angle.
The deflection angle is the angle relative to the last (previous) line
segment formed from the next-to-last point to the last point of the
geometry supplied by the command. The azimuth direction setting,
clockwise or counterclockwise, from the **[Units and
Formats](unique_values_dialog_box.htm "Unique Value Thematic Options"){#h130962
.jumptemplate target="_self"}** tab on the **Coordinate System** dialog
box is used to specify whether the positive deflection angle goes in the
clockwise or counterclockwise direction relative to the last line
segment.

The **Distance and Direction** right-click menu allows you to select
**Cancel Construction Aid** to end the construction aid and to resume
the previous placement or editing command.

The shortcut key for this construction aid is "D".

The following workflow shows an example of using **Distance and
Direction** for constructing a point geometry with **Insert Feature**.
 (This construction aid can also be used with the **Insert Feature**,
**Continue Geometry**, **Redigitize Geometry**, **Split Feature**, and
**Edit Geometry** commands.)

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage).

2.  Select a feature class from the **[Insert
    Feature](insert_feature_dockable_control.htm "Insert Feature Dockable Control"){#h131089
    .jumptemplate target="_self"}** dockable control.

3.  Click the **Options** button to open the **[Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** tab of the **Options** dialog box.

4.  Select **Azimuth** as the **Default direction type**; then click
    **OK**.

5.  Click in the map window to place the first point.

6.  Right click to open the **[Insert Feature right-click
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}**.

7.  Select **Distance and Direction** from the menu.

8.  Type a distance value into the **Distance** text box.

9.  Type the direction azimuth value into the **Direction** text box.

10. Press Enter, or click in the map window to place the second point.

11. Select **Deflection angle** from the drop-down list.

    The angle unit setting on the **Units and Formats** tab of the
    **Coordinate System** dialog box replaces the azimuth unit on the
    **Distance and Direction** dockable control, and the azimuth value
    is converted to the angle format conforming to the angle unit.

12. Type a deflection angle value into the **Direction** text box.

13. Press Enter, or click in the map window.

14. Select **Bearing** from the **Direction** drop-down list.

    The bearing unit setting on the **Units and Formats** tab of the
    **Coordinate System** dialog box replaces the azimuth unit on the
    **Distance and Direction** dockable control, and the azimuth value
    is converted to the bearing format conforming to the bearing unit.

15. Type a direction bearing value in the **Direction** text box.

16. Press Enter, or click in the map window to place the point, to exit
    the construction aid, and to return to the **Insert Feature**
    command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.
