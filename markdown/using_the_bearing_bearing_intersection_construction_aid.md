## Using the Bearing/Bearing Intersection Construction Aid {#t130945 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command.  The **Bearing/Bearing Intersection** construction aid
allows you to construct a point at the intersection of two lines defined
by specified bearing directions from two different locations that may or
may not be snapped to existing features.  After the point is placed, the
construction aid returns you to the command from which it was started so
that you can continue your placement or editing workflow.  

With **Bearing/Bearing Intersection**, you define two bearing lines, and
then the construction aid places a point at the intersection of the two
bearing lines.  Each bearing line is defined by specifying an origin
point, either by clicking the mouse in the map window, while possibly
snapping to an existing feature, or by precision keyin.  The direction
of the bearing line is then specified by typing in a bearing value.  If
these two bearing lines intersect, the intersection point is returned to
the controlling command by clicking anywhere in the map window for
confirmation.

The **Bearing/Bearing Intersection** right-click menu allows you to
quickly access the following two actions while using the construction
aid:

- **Cancel Construction Aid** - The construction aid ends, and the
  controlling command resumes its previous placement and editing.
- **Remove Last Point** - Removes the last placed start point.

The shortcut key for this construction aid is "SHIFT+I".

The following workflow shows an example of using **Bearing/Bearing
Intersection** for constructing a point geometry.  (This construction
aid can also be used with the **Insert Feature**, **Continue Geometry**,
**Redigitize Geometry**, **Split Feature**, and **Edit Geometry**
commands.)

1.  With the **Insert Feature** command active and while placing a point
    geometry, right click to open the **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}** right-click menu.

2.  Select **Bearing/Bearing Intersection** from the menu.

3.  Click in the map window to select the start point of the first
    bearing line.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Vector and raster
    snaps are honored during this operation.

4.  Type a valid bearing value in the **Bearing 1** text box of the
    **[Bearing/Bearing
    Intersection](bearing_bearing_intersection_dockable_control.htm "Bearing/Bearing Intersection Dockable Control"){#h130948
    .jumptemplate target="_self"}** dockable control.

5.  Click to place a start point of the second bearing line.

6.  Type a valid bearing value in the **Bearing 2** text box so that the
    two bearing lines intersect.

7.  Press Enter or click in the map window to place the point, to exit
    the construction aid, and to return to the **Insert Feature**
    command.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.
