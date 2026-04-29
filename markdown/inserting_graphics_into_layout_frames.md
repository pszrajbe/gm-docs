#### Inserting Graphics into Layout Frames {#t132181 .heading4}

**Insert Graphics into Layout Frames** lets you insert map graphics into
existing layout frames defined with the **[Insert Layout
Frames](inserting_layout_frames.htm "Inserting Layout Frames"){#h132182
.jumptemplate target="_self"}** command.  With this command, you select
the appropriate layout frame group or map layout frame before starting
the command.  The layout frames are **intelligent**; they know what type
of map graphic item (map, legend, and so forth) should be placed in each
layout frame.  You can also use this command on existing populated
layout frames to replace existing map graphics.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} To insert a single map into a
layout sheet, without predefined layout, use the **Insert Map** command.

When you start the command, the **Insert Graphics into Layout Frames**
dialog box indicates which marginalia items are included in the layout
frame group.  The checked items were selected and placed with **Insert
Layout Frames**, and the unchecked items did not have the marginalia
layout frames placed, or they have since been deleted.  This dialog box
also lets you define the map definition consisting of the originating
map window, geographic extent, plot scale, and static/dynamic status.

When map graphics are placed in a layout sheet, they are placed as a
group composed of a required map and its associated marginalia. The
marginalia are **intelligent**, knowing what map they are associated
with. Marginalia items available for placement include a legend, north
arrow, and scale bar. Display parameters used for rendering the
marginalia in the layout sheet are based on their respective properties
defined in the originating map window.  Marginalia items will be sized
to fit into their respective layout frames.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} After the map has been placed,
there is an assortment of tools and commands available that can be used
to adjust the graphic display of the map. When a map on a layout sheet
is selected, handles appear on the corners and sides. These handles can
be used to make adjustments to the map.  The map can be scaled using the
corner handles. If the map was placed using Map Window or Rectangle
geographic extent methods, the map extent can be increased (by 20%) or
reduced using the side handles.  In addition, when a map is selected,
there are several commands available on the **Layout** tab or
right-click menu to make additional adjustments: **Map Pan**, **Map Zoom
In**, and **Map Zoom Out**.  Any scale bars associated with a map that
has been scaled using any of these tools or commands will automatically
be regenerated.  Maps can be moved after placement, but they cannot be
rotated.

Inserting Map Graphics into Layout Frames

1.  Verify that there is a map window available that contains data, that
    the marginalia to be inserted have been properly defined, and that
    the layout frames have been placed using the **Insert Layout
    Frames** command (or by importing a GeoMedia Layout Sheet, *.glt*).

2.  Select the appropriate layout frame group or map frame in the layout
    window into which you want to insert the new map graphics. You can
    replace existing map graphics by selecting a group that already
    contains map graphics.

3.  Select **Layout \> Composition \> Layout Frames \> Insert Graphics
    into Layout Frames** to open the **[Insert Graphics into Layout
    Frames](insert_graphics_into_layout_frames_dialog_box.htm "Insert Graphics into Layout Frames Dialog Box"){#h132183
    .jumptemplate target="_self"}** dialog box.

4.  Select the appropriate map window from the **Map Window** drop-down
    list.

5.  Select the appropriate **Geographic extent** method, and select
    and/or type any corresponding required parameters.

6.  Select the appropriate **Plot scale** method. For **User-defined**,
    type the appropriate scale.

7.  Select the **Static** or **Dynamic** option.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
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

8.  Click **OK**.

9.  If the geographic extent method selected is **Map Window**,
    **Spatial Filter**, **Geographic Frame**, or **Projected Frame**,
    there is no need for interaction in the map window.

    For the **Rectangle** geographic extent method, identify the first
    point of the rectangle in the map window; then move the cursor and
    attached rubber-banding rectangle to the opposing diagonal corner,
    and place a second point to define the extent of the rectangle.

    OR

    For the **Polygon** geographic extent method, identify the first
    point of the polygon in the map window; then move the cursor and
    attached rubber-banding polygon to another location, and select a
    second point. Continue selecting points until the polygon has been
    defined. Double-click to end.

    OR

    For the **Existing Shape** geographic extent method, select a shape
    in the map window to identify the extent that you want.

    The map and any selected marginalia are automatically placed into
    their appropriate layout frames.  The newly inserted map is left in
    the select set.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The size of the map
    produced is based on the Plot scale and the Geographic extent.  If
    the map size exceeds the size of the layout sheet, you should reduce
    the plot scale and/or geographic extent or increase the paper size
    through **[Layout Window Page
    Setup](defining_the_layout_window_page_.htm "Defining the Layout Window Page Setup"){#h132138
    .jumptemplate target="_self"}**.

+-------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                      |
|                                                                               |
| [Adding and Updating Map Graphics in a Layout                                 |
| Sheet](132173.htm){target="_self"}                                            |
|                                                                               |
| [Inserting Layout Frames](inserting_layout_frames.htm){target="_self"}        |
|                                                                               |
| [Inserting Maps into Layout                                                   |
| Sheets](inserting_maps_into_layout_sheets.htm){target="_self"}                |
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
