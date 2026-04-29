## Using the Distance and Direction From Point Construction Aid {#t131098 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command. The **Distance and Direction From Point** construction aid
allows you to construct a point at the specified distance and direction
from a specified location that may or may not be snapped to existing
features. After the point is placed, the construction aid returns you to
the command from which it was started so that you can continue your
placement or editing workflow.  

With **Distance and Direction From Point**, you specify a location, a
distance value, and a direction value using the **Distance and Direction
From Point** dockable control, and then the construction aid places a
point at the specified distance and direction from the specified
location.  You can specify the direction in one of two ways, as an
azimuth or as a bearing. You can modify the distance and direction
values to your satisfaction. A point appears dynamically in the map
window during modification to reflect the specified distance and
direction from the user-supplied reference location.

The **Distance and Direction From Point** right-click menu allows you to
quickly access the following two actions while using the construction
aid:

- **Cancel Construction Aid** - The construction aid ends and the
  controlling command resumes its previous placement and editing.
- **Remove From Point** - Removes the From point and you have to specify
  the From point again.

The shortcut key for this construction aid is \"M\".

The following workflow shows an example of using **Distance and
Direction From Point** for constructing a point geometry with **Insert
Feature**.  (This construction aid can also be used with the **Insert
Feature**, **Continue Geometry**, **Redigitize Geometry**, **Split
Feature**, and **Edit Geometry** commands.)

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage).

2.  Select a feature class from the **[Insert
    Feature](insert_feature_dockable_control.htm "Insert Feature Dockable Control"){#h131089
    .jumptemplate target="_self"}** dockable control.

3.  Press the **Options** button to open the **[Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** tab of the **Options** dialog box.

4.  Select **Azimuth** as the **Default direction type**; then click
    **OK**.

5.  Right click to open the **[Insert Feature right-click
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}**.

6.  Select **Distance and Direction From Point** from the menu.

7.  Click in the map window to select a point.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Vector and raster
    snaps are honored during this operation.

8.  Type a distance value into the **Distance** text box.

9.  Type the direction azimuth value into the **Direction** text box.

10. Press Enter, or click in the map window.

11. Repeat Steps 5 through 7.

12. Select **Bearing** from the **Direction** drop-down list.

    The bearing unit setting on the **Units and Formats** tab of the
    **Coordinate System** dialog box replaces the azimuth unit on the
    **Distance and Direction** dockable control, and the azimuth value
    is converted to the bearing format conforming to the bearing unit.

13. Type a direction bearing value in the **Direction** text box.

14. Press Enter, or click in the map window to place the point, to exit
    the construction aid, and to return to the **Insert Feature**
    command.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.
