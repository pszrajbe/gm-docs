## Using the Distance/Distance Intersection Construction Aid {#t131100 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command.  The **Distance/Distance Intersection** construction aid
allows you to construct a point at the intersection of specified
distances from two different locations that may or may not be snapped to
existing features.  After the point is placed, the construction aid
returns you to the command from which it was started so that you can
continue your placement or editing workflow.  

With **Distance/Distance Intersection**, you define two overlapping
circles.  Each circle is defined by specifying an origin point, either
by clicking in the map window, while possibly snapping to an existing
feature, or by precision keyin using the [Precision
Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
.jumptemplate target="_self"}. The radius of the circle is then
specified by either dragging the mouse or by the keyin of the radius
value.  The intersection point is then chosen and returned to the
controlling placement or editing command by clicking the mouse while
within the locate tolerance of the appropriate intersection.

The **Distance/Distance Intersection** right-click menu allows you to
quickly access the following two actions while using the construction
aid:

- **Cancel Construction Aid** - The construction aid ends and the
  controlling command resumes its previous placement and editing.
- **Remove Last Input** - Reverts back to the previous step in the
  construction aid workflow.

The shortcut key for this construction aid is \"I\".

The following workflow shows an example of using **Distance/Distance
Intersection** for constructing a point geometry.  (This construction
aid can also be used with the **Insert Feature**, **Continue Geometry**,
**Redigitize Geometry**, **Split Feature**, and **Edit Geometry**
commands.)

1.  With the **Insert Feature** command active and while placing a
    point, right click to open the **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}** right-click menu.

2.  Right click to open the **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_2
    .jumptemplate target="_self"}** right-click menu.

3.  Select **Distance/Distance Intersection** from the menu.

4.  By clicking in the map window or by precision keyin using the
    **[Precision
    Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841_2
    .jumptemplate target="_self"}** dockable control, select a point as
    the start point of the first distance.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Vector and raster
    snaps are honored during this operation.

5.  Type a distance value into the **Distance 1** text box; then press
    Enter to place the first circle.

    A circle with the first point as the origin and with the specified
    distance (radius) appears.  The circle displays dynamically as you
    type a value for the distance.

    OR

    Click the **Lock** button next to the **Distance 1** text box; then
    drag the cursor in the map window to define a distance from the
    first point; then click in the map window to accept when the circle
    you want is displayed.

    A circle is displayed in dynamics, with the first point as the
    origin, as the cursor is moved in the map window.  As the cursor is
    moved, the distance value in the **Distance 1** text box is updated
    accordingly.

6.  Using either the mouse or a precision keyin, select a second point
    as the origin of the second circle.

7.  Specify the distance from the second point by typing a valid
    distance into the **Distance 2** text box; then press Enter.

    A circle with the first point as the origin and with the specified
    distance (radius) appears.  The circle displays dynamically as you
    type a value for the distance.

    OR

    Unlock the **Lock** button next to the **Distance 2** text box; then
    drag the cursor in the map window to define a distance from the
    second point; then click in the map window to accept when the circle
    you want is displayed.

    A circle is displayed in dynamics with the second point as the
    origin.  As the cursor is moved, the radius value in the **Distance
    2** text box is updated accordingly.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the second
    circle does not overlap the first circle, the radius of the second
    circle must be modified such that an overlap occurs before the
    second circle can be accepted using a click.  If an attempt is made
    to accept the second circle when it does not overlap the first
    circle, the error message **Specified values do not result in an
    intersection**. is displayed, and you are again prompted to specify
    the radius of the second circle using one of the above methods.

8.  Hover the cursor in the map window so that it is within the locate
    tolerance of the appropriate candidate construction point and so
    that the point is highlighted.

9.  Click at the location of the highlighted point to place it, causing
    the circles to disappear and the construction aid to be exited, and
    to return to the **Insert Feature** command.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.
