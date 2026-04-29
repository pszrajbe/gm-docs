## Using the Delta X and Delta Y Construction Aid {#t130951 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command.  The **Delta X and Delta Y** construction aid allows you to
construct a point at specified distances in the horizontal and vertical
directions from the last point of the input geometry supplied by the
controlling placement or editing command.  After the point is placed,
the construction aid returns you to the command from which it was
started so that you can continue your placement or editing workflow.  

With **Delta X and Delta Y**, you specify a horizontal distance and a
vertical distance, and then the construction aid returns a point
geometry at the specified distances in the horizontal and vertical
directions from the last point specified by the controlling command.
 You can modify the distance values to your satisfaction.  A point
appears dynamically in the map window during modification to reflect the
specified distances from the user-supplied reference location.

The **[Delta X and Delta
Y](delta_x_and_delta_y_dockable_control.htm "Delta X and Delta Y Dockable Control"){#h130952
.jumptemplate target="_self"}** dockable control allows you to enter the
distance values in the horizontal and vertical direction from the last
point of input geometry supplied by the controlling placement or editing
command.

The **Delta X and Delta Y** right-click menu allows you to select
**Cancel Construction Aid** to end the construction aid and resume the
previous placement or editing command.

The shortcut key for this construction aid is \"Y\".

The following workflow shows an example of using **Delta X and Delta Y**
for constructing a point geometry.  (This construction aid can also be
used with the **Insert Feature**, **Continue Geometry**, **Redigitize
Geometry**, **Split Feature**, and **Edit Geometry** commands.)

1.  With the **Insert Feature** command active, and while placing a
    point, click to place the first point, and right click to open the
    **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}** right-click menu.

2.  Select **Delta X and Delta Y** from the menu.

3.  Type a distance value into the **Delta X** text box of the **[Delta
    X and Delta
    Y](delta_x_and_delta_y_dockable_control.htm "Delta X and Delta Y Dockable Control"){#h130952_2
    .jumptemplate target="_self"}** dockable control.

4.  Press Tab.

5.  Type a distance value in the **Delta Y** text box.

    The point is displayed at the specified distances in the horizontal
    and vertical directions from the first placed point.  A line is also
    displayed from the first placed point to the dynamic point in the
    map window.

6.  Press Enter or click in the map window to place the point, to exit
    the construction aid, and to return to the **Insert Feature**
    command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and return to the controlling command.
