##### Updating the Map Objects in All Map Windows {#t130895 .heading5}

**Home \> Extent \> Update** redraws the graphics in all [map
windows](javascript:toggleInline('130837') "map window"){#h130837
.expandinginlinetemplate target="_self"}[ The window in which you view
feature geometries, images and labels, as well as the North arrow, scale
bar, and legend.]{#d130837 .expandinginline style="display:none"} in
which the loading of data in the legend was terminated by the ESC key.
It will attempt to reload graphics data beginning at the point in the
legend where the interruption occurred.

This command also updates map windows in which a user-created command
modified the view contents (modified the legend contents) but did not
update the view display.

1.  Verify that a [map
    window](javascript:toggleInline('130837_2') "map window"){#h130837_2
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837_2 .expandinginline
    style="display:none"} is active.
2.  Select **Home \> Extent \> Update**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- This command is only available when a map window is active.
- This command will update the contents of all map windows in which the
  loading of the data in the legend was terminated by ESC.
- You can use ![Application button](o441016.png){#f441016
  .hgdalloutputslinkedgeomediatemplate height="24" width="45" vspace="0"
  hspace="0" align="bottom" border="0"} **\> Options \> General** to
  specify the display of the view extent or the zoom scale in the status
  bar. See [Setting
  Options](setting_options.htm "Setting Options"){#h130882 .jumptemplate
  target="_self"} for more information.
- This command is self-terminating.
- You can create a command, such as one that modifies the contents of a
  map window (for example, modifies the legend) but does not update the
  display, by accessing the software's [automation
  layer](javascript:toggleInline('130896') "automation layer"){#h130896
  .expandinginlinetemplate target="_self"}[ Software interface that
  allows you to customize the software without using the delivered
  GUI.]{#d130896 .expandinginline style="display:none"}. See the
  Programming Utilities Help for more information.
- Used when the loading of graphics data has been interrupted.
- This command does NOT refresh the map view if the legend contents have
  not changed.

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
| [Panning in a Map                                                     |
| Window](panning_in_a_map_window.htm){target="_self"}                  |
|                                                                       |
| [Fitting All Map Objects In the Active Map                            |
| Window](fitting_all_map_objects_in_the_a.htm){target="_self"}         |
|                                                                       |
| [Fitting Selected Map Objects in the Active Map                       |
| Window](fitting_selected_map_objects_in_.htm){target="_self"}         |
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
