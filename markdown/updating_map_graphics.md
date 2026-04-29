#### Updating Map Graphics {#t132155 .heading4}

**(Layout Window Only)**

**Update Map Graphics** lets you manually update static maps in the
layout window, regenerating the raster *snapshot* based on the
originating map window's current settings.  To use this command, the
originating map window must exist, not having been deleted or renamed.
 In the update, the existing map and legend are replaced with new
graphics based on the settings currently defined in the originating map
window.  However, old-style legends (before GeoMedia 5.2 and GeoMedia
Professional 5.2) are not updated in any way; you must delete and
reinsert them.  Furthermore, the north arrow and the scale bar are not
updated; you must use their respective **Properties** commands to update
them.  To use **Update Map Graphics**, you select a populated map frame
(or old-style group of frames; map and marginalia) and then run the
command.

Maps placed in dynamic mode are not supported by this command because
any changes to the content of the originating map window (adding feature
classes or queries, changing styles of legend entries, and so forth) are
automatically updated in the layout window.  Only maps placed in static
mode are eligible for this command. Maps can be made static in one of
two ways:

- The **Insert Map** or **Insert Graphics into Layout Frames** command
  was used to insert map graphics into a layout frame in the layout
  window using the **Static** mode, not the **Dynamic** mode, or
- The **Map Properties** command was used to change a populated map
  frame from **Dynamic** to **Static** mode.

When the update is performed, the size of the map frame always remains
the same.  If you have scaled, cropped, or expanded the map layout frame
before the update using the **Scale** command or the file handles of the
map object, the update honors the current map frame settings.  If you
have rotated the map window after the initial placement and before the
update, the update ignores the map window rotation, only refreshing the
contents of the map frame.  The updated result never alters the current
map frame settings (size, rotation, and so forth).  The placement of the
updated map is such that the center of the map being updated within the
layout frame is coincident with the center of the layout frame that was
originally placed for all extraction methods.  

In terms of the map definition specified in the **Insert Map** or
**Insert Graphics into Layout Frames** commands, the following
conditions are applied during the update:

- The originating map window selection is maintained.
- The size, rotation, and origin of the current map frame are maintained
  regardless of the extraction method used during the original map
  placement.
- The originating plot scale (**User-defined** or **Fit to Frame**)
  setting is maintained.
- After the map graphics are updated, any associated layout window
  marginalia are synchronized with the map graphics, using the same
  rules that are followed when dynamic maps are updated automatically.  

To Update Map Graphics

1.  **Verify the following conditions:**
    - A selected, populated map frame or a selected, populated map frame
      group with the map graphics to be updated exists in the layout
      sheet.
    - The map window that was used for the original placement of the
      static map exists.
2.  Select the static map frame.
3.  Select **Layout \> Map Content \> Map Graphics \> Update Map
    Graphics** to update the map graphics in the selected map frame and
    to exit the command.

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
| [Inserting Graphics into Layout                                               |
| Frames](inserting_graphics_into_layout_frames.htm){target="_self"}            |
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
