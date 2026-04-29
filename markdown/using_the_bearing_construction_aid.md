## Using the Bearing Construction Aid {#t131166 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command. The **Bearing** construction aid allows you to restrict
placement to an absolute bearing angle for linear and area geometries.
You type the angle into the pop-up **Bearing** dockable control. The
default angle is 0.  After the segment is placed, the construction aid
returns you to the command from which it was started so that you can
continue your placement or editing workflow.  

The **Bearing** right-click menu allows you to select **Cancel
Construction Aid** to end the construction aid and to resume the
previous placement or editing command.

The shortcut key for this construction aid is \"B\".

The following workflow shows an example of using the **Azimuth** and
**Bearing** construction aids for inserting a feature:

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage).
2.  Select a feature class with linear or area geometry to place.
3.  Digitize a few vertices.
4.  Right click to open the **[Insert Feature right-mouse
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}**.
5.  Select the **Azimuth** construction aid.
6.  Type an appropriate azimuth angle value in the placement angle field
    on the **Azimuth** dockable control to place the next points
    constrained to the typed azimuth angle, based on the cursor
    position. The azimuth setting on the **GeoWorkspace Coordinate
    System** dialog box is honored.
7.  Click to place the point(s).
8.  Press Esc to end the **Azimuth** construction aid and to return to
    **Insert Feature**.
9.  Select **Bearing** from the **Insert Feature** right-click menu.
10. Type the appropriate bearing angle value in the placement angle
    field of the **Bearing** dockable control to place the next points
    constrained to the typed bearing angle, based on the cursor
    position.
11. Press Esc to exit the construction aid and to return to **Insert
    Feature**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.
