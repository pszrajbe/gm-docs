#### Inserting Maps into Layout Sheets {#t132177 .heading4}

**Insert Map** inserts a single map into a layout sheet, without
predefined layout frames.  Once you insert a map, you can then place
associated marginalia with the individual commands for their respective
placement:  **Insert Legend**, **Insert North Arrow**, and **Insert
Scale Bar**.  The graphic properties and size of the marginalia placed
using these commands are determined by the current map window settings
for each marginalia item.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} To insert map graphics into an
existing layout frame, use the **Insert Graphics into Layout Frames**
command.

In the layout window, a **map** is a subset of a map window that is
placed into the layout sheet; it is defined in terms of the originating
map window, geographic extent, and plot scale.  Layout sheets can
contain multiple maps, each having unique parameters such as geographic
extent and plot scale.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} After the map has been placed,
there is an assortment of tools and commands available that can be used
to adjust the graphic display of the map. When a map on a layout sheet
is selected, handles appear on the corners and sides.  These handles can
be used to make adjustments to the map.  The map can be scaled using the
corner handles. If the map was placed using Map Window, Rectangle, or
Paper Size geographic extent methods, the map extent can be increased or
reduced using the side handles.  In addition, when a map is selected,
there are several commands available on the **Layout** tab or
right-click menu to make additional adjustments: **Map Pan**, **Map Zoom
In**, and **Map Zoom Out**.  Any scale bars associated with a map that
has been scaled using any of these tools or commands will automatically
be regenerated. Maps can be moved after placement, but they cannot be
rotated.

Inserting a Map into a Layout Sheet

1.  Verify that there is a map window available that contains data.

2.  In the layout window, select **Layout \> Composition \> Map and
    Marginalia \> Insert Map**.

3.  Select the appropriate map window from the **Map Window** drop-down
    list on the **[Insert
    Map](insert_map_dialog_box.htm "Insert Map Dialog Box"){#h132178
    .jumptemplate target="_self"}** dialog box.

4.  Select the appropriate **Geographic extent** method, and select
    and/or type any corresponding required parameters.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you maximize a
    map window and use **Insert Map** to place graphics with **Map
    Window** as the geographic extend method, the software uses the
    non-maximized frame of the map window, which may be less than what
    you see in the maximized view.

5.  Type the appropriate plot scale value in the **User-defined** field.

6.  Select the **Static** or **Dynamic** option.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Plotting
    performance and quality may be affected by the **Static** or
    **Dynamic** mode selection. When map graphics are placed in the
    layout window using **Static** mode, they are rendered at the screen
    resolution, which is usually less than the plotting device
    resolution. In general, **Static** mode graphics plot faster than
    **Dynamic** mode graphics, but they produce a reduced overall
    quality (than **Dynamic** mode graphics). The degree of improved
    performance or quality degradation using **Static** over **Dynamic**
    mode is based on the density of the data being plotted relative to
    the resolution of the plotter device selected. This is especially
    evident when plotting high resolution images in the layout window.

7.  Click **OK**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_4
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The size of the map
    produced is based on the Plot scale and the Geographic extent. If
    the map size exceeds the size of the layout sheet, you should reduce
    the plot scale and/or geographic extent or increase the paper size
    through **Layout Window Page Setup**.

8.  If the geographic extent method selected is **Map Window**,
    **Spatial Filter**, **Geographic Frame**, or **Projected Frame**,
    there is no need for interaction in the map window. Go to Step 9.

    For the **Rectangle** geographic extent method, identify the first
    point of the rectangle in the map window; then move the cursor and
    attached rubber-banding rectangle to the opposing diagonal corner,
    and place a second point to define the extent of the rectangle.

    OR

    For the **Polygon** geographic extent method, identify the first
    point of the polygon in the map window; then move the cursor and
    attached rubber-banding polygon to another location, and select a
    second point. Continue selecting points until the polygon has been
    defined. Double click to end.

    OR

    For the **Paper Size** geographic extent method, move the cursor and
    attached fixed rectangle in the map window to the appropriate
    location, and place a point to identify the origin of the extent.

    OR

    For the **Existing Shape** geographic extent method, select a shape
    in the map window to identify the appropriate extent.  After
    selecting the shape, you are prompted to select a snap point on the
    boundary. The snap point selected will become the origin for the
    shape, allowing you to snap to existing graphics in the layout
    sheet.

    You are prompted to place the origin of the map in the layout
    window.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_5
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} At the prompt for
    the placement of the map in the layout window, you can stop the
    placement and redisplay the **Insert Map** dialog box by pressing
    the right mouse button.

9.  Move the cursor and attached rectangle to the location where you
    want to place the map, and click the left mouse button. The
    rectangle defines the maximum extent of the map frame before
    clipping occurs. After the layout frame has been placed, it will be
    populated with the map\'s graphics, and clipping will be performed
    if necessary.

![light_bulb_icon](light_bulb_icon.png){#f769381_6
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- When the dialog box is displayed, you can exit the command by pressing
  ESC.
- When the dialog box is not displayed, you can back up in the command
  one step by clicking the right mouse button.

+-------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                      |
|                                                                               |
| [Adding and Updating Map Graphics in a Layout                                 |
| Sheet](132173.htm){target="_self"}                                            |
|                                                                               |
| [Inserting Layout Frames](inserting_layout_frames.htm){target="_self"}        |
|                                                                               |
| [Inserting Graphics into Layout                                               |
| Frames](inserting_graphics_into_layout_frames.htm){target="_self"}            |
|                                                                               |
| [Updating Map Graphics](updating_map_graphics.htm){target="_self"}            |
|                                                                               |
| [Modifying Map Properties](modifying_map_properties.htm){target="_self"}      |
|                                                                               |
| [Modifying Object                                                             |
| Properties](modifying_object_properties.htm){target="_self"}                  |
|                                                                               |
| [Inserting a Legend into a Layout                                             |
| Window](inserting_a_legend_into_a_layout_window.htm){target="_self"}          |
|                                                                               |
| [Customizing the Layout                                                       |
| Legend](customizing_the_layout_legend.htm){target="_self"}                    |
|                                                                               |
| [Modifying Map Window Legend Properties in                                    |
| Layout](modifying_map_window_legend_properties_in_layout.htm){target="_self"} |
|                                                                               |
| [Converting a Layout Legend or Symbol to                                      |
| Graphics](converting_a_layout_legend_to_graphics.htm){target="_self"}         |
|                                                                               |
| [Inserting a North Arrow into a Layout                                        |
| Window](inserting_a_north_arrow_into_a_layout_window.htm){target="_self"}     |
|                                                                               |
| [Inserting a Scale Bar into a Layout                                          |
| Window](inserting_a_scale_bar_into_a_layout_window.htm){target="_self"}       |
+-------------------------------------------------------------------------------+
