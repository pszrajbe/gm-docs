## Using the Distance Along Feature Construction Aid {#t131116 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command. The **Distance Along Feature** construction aid allows you
to use relative placement when you know the location of the next point
only by its relationship to another point. When digitizing, you can snap
to temporary locations without actually placing a point.

**Distance Along Feature** allows you to snap to a location at a
specified distance along a feature. You must enter a distance in the
**[Distance Along
Feature](distance_along_feature_dockable_.htm "Distance Along Feature Dockable Control"){#h131117
.jumptemplate target="_self"}** dockable control; then you must indicate
the starting point from which the next point will be offset. A line will
be drawn from the last vertex placed for the feature being digitized to
the point at the specified distance along the feature. This location is
dynamic and will move as the mouse cursor moves to indicate a new snap
point. The feature will be highlighted in the direction the feature was
digitized, but it can be switched by clicking the **Switch Direction**
button on the **Distance Along Feature** dockable control, or by
pressing the Tab key.

The **Distance Along Feature** right-click menu allows you to select
**Cancel Construction Aid** to end the construction aid and to resume
the previous placement or editing command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.

The shortcut key for this construction aid is \"G\".

The following workflow shows an example of using **Distance Along
Feature** for constructing a point geometry with **Insert Feature**.

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage).

2.  Select a feature class to place.

3.  Place the first point.

4.  Place the second point.

5.  Right click to display the **[Insert Feature right-mouse
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}**.

6.  Select the **Distance Along Feature** construction aid.

7.  Type the appropriate distance in the **Distance Along Feature**
    dockable control.

8.  Indicate the source location by hovering over a vertex or midpoint
    of the geometry you want to place the next point at a distance
    along.

    The feature is drawn in dynamics from the last point placed to the
    specified distance along the feature from the current cursor snap
    point.

9.  Move the cursor along the feature.

    The dynamic segment connecting the last point placed and a point
    that is the specified distance along the feature is moved as the
    cursor is moved.

10. Click **Switch Direction** on the **Distance Along Feature**
    dockable control.

11. Click to accept and to determine direction.

    The control is dismissed, and focus is returned to the mode that was
    active before the **Distance Along Feature** temporary placement
    mode was chosen.

    OR

    If multiple features are within the locate tolerance of the cursor,
    the **PickQuick** (ellipsis) cursor displays. Continue to *Step 12.*

12. Click to display the **PickQuick** dialog box.

13. Move the cursor over a number on the **PickQuick** dialog box to
    select a feature.

    The feature is drawn in dynamics from the last point placed to the
    specified distance and direction along the corresponding selected
    feature from the current cursor snap point.

14. Click the selected number on the **PickQuick** dialog box to place
    the next vertex at the specified distance and direction along the
    corresponding selected feature.

    The **PickQuick** dialog box and the **Distance Along Feature**
    dockable control are dismissed, and focus is returned to the mode
    that was active before the **Distance Along Feature** temporary
    placement mode was chosen.
