##### Panning in a Map Window {#t131156 .heading5}

Panning allows you to move in any direction from a specific point in a
map window to see other areas of the map.

There are two ways to pan. You can use the **Pan** command found on the
Home ribbon tab and on the right-click context menu when clicking in the
map window. In addition you can use the mouse wheel to pan.

In both cases there are two modes for panning, dynamic and fast, which
are set through the **When panning map windows** options on the **[Map
Display](map_display_tab.htm "Map Display Tab"){#h130898 .jumptemplate
target="_self"}**
[tab](map_display_tab.htm "Map Display Tab"){#h130898_2 .jumptemplate
target="_self"} of the **Options** dialog box. You can switch between
dynamic and fast panning by changing the selected option.  

The **Use dynamic pan** option means that all the graphics in the map
window move continuously in unison with the mouse cursor when panning is
performed as you press and hold the left mouse button.  Essentially, you
are "grabbing" the map in a specific location and pulling that location
dynamically to a new position in the map window.

The **Use fast pan** option means that the graphics in the map window
remain fixed while panning is performed, thus limiting the number of map
window redraw operations.  This mode is useful if the map window
contains a large number of graphic objects, images in particular, which
results in dynamic panning not being smooth and efficient because it
takes too long to continuously redraw the window due to the large number
of graphic objects.  In performing fast panning, the graphics do not
move until the left mouse button is released.

To Use Dynamic Pan

1.  On the **[Map
    Display](map_display_tab.htm "Map Display Tab"){#h130898_3
    .jumptemplate target="_self"}** tab of the **Options** dialog box,
    make sure the **Use dynamic pan** option button is selected.
2.  Verify that a [map
    window](javascript:toggleInline('130837') "map window"){#h130837
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837 .expandinginline
    style="display:none"} is active.
3.  Select **Home \> Extent \> Pan**. The screen cursor changes to a
    hand.
4.  Press and hold the left mouse button in the view of the map window
    in which you want to pan.
5.  Drag the mouse to pan the view.
6.  To exit **Pan**, press ESC, click the right mouse button, or choose
    another command from the menu. Otherwise the command remains active
    for another pan operation.

``` preformatted-small
```

To Use Fast Pan

1.  On the **Map Display** tab of the **Options** dialog box, make sure
    the **Use fast pan** option button is selected.

2.  Verify that a [map
    window](javascript:toggleInline('130837_2') "map window"){#h130837_2
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837_2 .expandinginline
    style="display:none"} is active.

3.  Select **Home \> Extent \> Pan**. The screen cursor changes to a
    hand.

4.  Press and hold the left mouse button in the view of the map window
    in which you want to pan.

    As the cursor is moved, a dashed line indicates the pan distance and
    direction from the pan starting point.  Graphics remain fixed.

5.  Release the left mouse button to indicate the pan ending point.

    The map view is redrawn with the pan starting point moved to the pan
    ending point.

6.  To exit **Pan**, press ESC, click the right mouse button, or choose
    another command from the menu. Otherwise the command remains active
    for another pan operation.

``` preformatted-small
```

To Pan with the Mouse Wheel

1.  Press and hold the middle mouse button in the view of the map window
    in which you want to pan.
2.  Drag the mouse to pan the view. Note that the dynamic pan / fast pan
    setting is honored here as well as in the Pan command.

``` preformatted-small
```

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If more than one map window is open, this command does not require a
  separate step to activate the map window of choice before starting the
  command. Instead, the pan start point will also serve to activate the
  map window of choice.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Viewing Map Window Information](131283.htm){target="_self"}          |
|                                                                       |
| [Viewing Information in a Map                                         |
| Window](viewing_information_in_a_map_win.htm){target="_self"}         |
|                                                                       |
| [Displaying and Entering Cursor Coordinates in a Map                  |
| Window](displaying_and_entering_cursor_c.htm){target="_self"}         |
|                                                                       |
| [Zooming In the Map Window or Layout                                  |
| Window](zooming_into_a_map_window.htm){target="_self"}                |
|                                                                       |
| [Zooming Out of a Map                                                 |
| Window](zooming_out_of_a_map_window.htm){target="_self"}              |
|                                                                       |
| [Zooming to Nominal Map                                               |
| Scale](zooming_to_nominal_map_scale.htm){target="_self"}              |
|                                                                       |
| [Center Map](663592.htm){target="_self"}                              |
|                                                                       |
| [Restoring a Previous View in a Map                                   |
| Window](restoring_a_previous_view_in_a_m.htm){target="_self"}         |
|                                                                       |
| [Fitting All Map Objects In the Active Map                            |
| Window](fitting_all_map_objects_in_the_a.htm){target="_self"}         |
|                                                                       |
| [Fitting Selected Map Objects in the Active Map                       |
| Window](fitting_selected_map_objects_in_.htm){target="_self"}         |
|                                                                       |
| [Updating the Map Objects in All Map                                  |
| Windows](updating_the_map_objects_in_all_.htm){target="_self"}        |
|                                                                       |
| [Modifying Map Window                                                 |
| Properties](modifying_map_window_properties.htm){target="_self"}      |
|                                                                       |
| [Defining Display Properties for the Map                              |
| Window](defining_display_properties_for_.htm){target="_self"}         |
|                                                                       |
| [Displaying CAD Files](displaying_cad_files.htm){target="_self"}      |
|                                                                       |
| [Getting WMS Feature Information](156502.htm){target="_self"}         |
|                                                                       |
| [WMS Get Feature Info Dialog Box](156503.htm){target="_self"}         |
+-----------------------------------------------------------------------+
