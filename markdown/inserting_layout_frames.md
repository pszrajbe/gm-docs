#### Inserting Layout Frames {#t132174 .heading4}

**Insert Layout Frames** lets you design a map layout by placing layout
frames for the required map and optional marginalia items into the
layout sheet. Layout frames are containers that define the appropriate
location for the map, legend, scale bar, and north arrow in the map
layout. The layout frames placed for a set of map graphics are
automatically associated with one another. Multiple maps and their
corresponding marginalia items may be placed in a map layout, with each
map having its own associated marginalia. This command lets you create
templates and other plot layouts requiring map graphics to be placed in
fixed locations on the layout sheet.

When designing a map layout, it is important to consider the
relationship between the map graphic being placed into the layout frames
using the **Insert Graphics into Layout Frames** command and the
corresponding layout frames drawn using the **Insert Layout Frames**
command.  The size and shape of the map graphic items may not always fit
the drawn layout frames exactly, potentially requiring minor adjustments
to the map graphics after they have been placed into the layout sheet.
For the map being placed in the map layout frame, the Plot Scale is the
main consideration. With the **Fit to frame** plot scale option, the map
will automatically be scaled to fit the frame, performing a "best fit"
of the map's geographic extent into the drawn layout frame. When the map
is placed into the frame using the Map Window method, the map placed in
the layout frame will never be cropped, but will likely be increased in
size (flooded) in either the X or Y direction to fill the frame. With
the **User defined** plot scale option, the layout frame will be
enlarged or reduced in size to correspond with the keyed in plot scale.
 For marginalia items being placed into layout frames, the marginalia
item is sized based on a "best fit" into the existing marginalia layout
frame. The size of the placed marginalia item is likely to be moderately
adjusted during the **Insert Graphics into Layout Frames** process, and
therefore placement of marginalia layout frames should approximate the
appropriate location of the marginalia item.  The north arrow and
legends can be saved.  None of the marginalia should be rotated.

**Insert Layout Frames** is used in conjunction with the **Insert
Graphics into Layout Frames** command, where **Insert Layout Frames** is
used to define the location and placement of the layout frames for the
map graphics, and **Insert Graphics into Layout Frames** is used to
populate the layout frames. **Insert Layout Frames** lets you specify
the marginalia items you want to accompany the map in the map layout.
The marginalia layout frames are drawn after the map layout frame has
been placed. You cannot place marginalia items without placing a map. As
prompted, you draw a layout frame for the location of the map and then
additional layout frames for the selected marginalia. If you later
decide to add or to remove marginalia items, you can remove the
marginalia using the standard Delete command, and then add new
marginalia using the **Insert Legend**, **Insert North Arrow**, and
**Insert Scale Bar** commands.

Inserting Layout Frames into a Layout Sheet

1.  Select **Layout \> Composition \> Layout Frames \> Insert Layout
    Frames**.

2.  Select the appropriate marginalia check boxes on the **[Insert
    Layout
    Frames](insert_layout_frames_dialog_box.htm "Insert Layout Frames Dialog Box"){#h132175
    .jumptemplate target="_self"}** dialog box.

3.  Click **OK**.

    You are prompted to place the first point to indicate the extent of
    the map.

4.  Click to place the first point.

    Move the cursor to the location where you want to place the map
    layout frame (a dynamic rectangle appears anchored at the placed
    point); position the second point diagonal to the first to place a
    layout frame for the map; then click the left mouse button.

    If you selected marginalia in Step 2, you are prompted to place
    points to indicate the extent of each marginalia item selected.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} When the dialog box
    is displayed, you can exit the command by pressing ESC. When you are
    in the process of drawing layout frames after the dialog box has
    been dismissed, you can exit the command by double clicking with the
    mouse Reset button. At the prompt for the second point of a layout
    frame, you can undo the selected first point and move back to the
    prompt for the first point by pressing the mouse Reset button.

5.  Repeat the procedure of Step 4 until you have placed all the
    marginalia.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} After the layout frames have been
place, the layout frame group is placed in the select set, allowing you
to proceed with the **Insert Graphics into Layout Frames** command, if
appropriate.

+-------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                      |
|                                                                               |
| [Adding and Updating Map Graphics in a Layout                                 |
| Sheet](132173.htm){target="_self"}                                            |
|                                                                               |
| [Inserting Maps into Layout                                                   |
| Sheets](inserting_maps_into_layout_sheets.htm){target="_self"}                |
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
