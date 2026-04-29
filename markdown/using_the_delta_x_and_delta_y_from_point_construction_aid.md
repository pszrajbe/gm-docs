## Using the Delta X and Delta Y From Point Construction Aid {#t130955 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command.  The **Delta X and Delta Y From Point** construction aid
allows you to construct a point at specified distances in the horizontal
and vertical directions from a specified location that may or may not be
snapped to existing features.  After the point is placed, the
construction aid returns you to the command from which it was started so
that you can continue your placement or editing workflow.  

With **Delta X and Delta Y From Point**, you specify a location, a
horizontal distance, and a vertical distance, and then the construction
aid returns a point geometry at the specified distances in the
horizontal and vertical directions from the specified location.  You can
modify the distance values to your satisfaction.  A point appears
dynamically in the map window during modification to reflect the
specified distances from the user-supplied reference location.

The **[Delta X and Delta Y From
Point](delta_x_and_delta_y_from_point_dockable_control.htm "Delta X and Delta Y From Point Dockable Control"){#h130956
.jumptemplate target="_self"}** dockable control allows you to enter the
distance values in the horizontal and vertical direction from the
specified point.

The **Delta X and Delta Y From Point** right-click menu allows you to
quickly access the following two actions while using the construction
aid:

- **Cancel Construction Aid** - The construction aid ends and the
  controlling command resumes its previous placement and editing.
- **Remove From Point** - Removes the From point and you have to specify
  the From point again.

The shortcut key for this construction aid is \"P\".

The following workflow shows an example of using **Delta X and Delta Y
From Point** for constructing a point geometry.  (This construction aid
can also be used with the **Insert Feature**, **Continue Geometry**,
**Redigitize Geometry**, **Split Feature**, and **Edit Geometry**
commands.)

1.  With the **Insert Feature** command active and while placing a
    point, right click to open the **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}** right-click menu.

2.  Select **Delta X and Delta Y From Point** from the menu.

3.  Click in the map window to select a point.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Vector and raster
    snaps are honored during this operation.

4.  Type a distance value into the **Delta X** text box of the **[Delta
    X and Delta Y From
    Point](delta_x_and_delta_y_from_point_dockable_control.htm "Delta X and Delta Y From Point Dockable Control"){#h130956_2
    .jumptemplate target="_self"}** dockable control.

5.  Press Tab.

6.  Type a distance value in the **Delta Y** text box.

    The point is displayed at the specified distances in the horizontal
    and vertical directions from the point specified in Step 3.  A
    dashed line is also displayed from the specified point to the
    dynamic point in the map window.

7.  Press Enter or click in the map window to place the point, to exit
    the construction aid, and to return to the **Insert Feature**
    command.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and return to the controlling command.
