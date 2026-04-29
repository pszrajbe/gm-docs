##### Displaying CAD Files {#t131292 .heading5}

**Display CAD Files** allows you to quickly and easily display
MicroStation V7 IGDS and MicroStation V8 design files and AutoCAD
drawing files (*\*.dwg/\*.dxf*) in a map window based solely on
levels/layers without using the delivered Define CAD Server Schema File
utility. A complete understanding of CAD data is not required. **Display
CAD Files** automatically builds the CAD server schema (*.csd*) file
based on the levels/layers selected by the user, makes a connection to
that *.csd* file, and then displays the data in the active map window
according to the display options set on the **Advanced** tab. Depending
on the display options set, there is one legend (feature class) entry
displayed per selected level/layer, or there is a single legend entry
(feature class) displaying data of all the selected levels (if you want
to see the entire map without style differentiation between
levels/layers). You may also choose to display empty levels/layers (by
default, empty levels/layers are not displayed). In addition, you may
choose to specify if the features should be displayed with native
symbology. If so, the command constructs the CAD schema definition file
by exposing all the symbology-related graphic attributes (for example,
ElementColorRGB, ElementFillColorRGB).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can change the selection of
attributes exposed for all feature classes by editing the *.csd* file
created by this command.

To support cells/blocks, this command creates an *.ini* file with the
keyword **SERVE CELL GEOMETRY:TRUE** and **SERVE CELL TEXT:TRUE** for
MicroStation V7/V8 and **SERVE BLOCK GEOMETRY:TRUE** for AutoCAD, and it
updates the newly built *.csd* file with this *.ini* file entry.

1.  Select **Manage Data \> Feature Data \> Display CAD Files**.

2.  On the
    **[General](general_tab_(display_cad_files).htm "General Tab (Display CAD Files)"){#h131293
    .jumptemplate target="_self"}** tab of the **[Display CAD
    Files](display_cad_files_dialog_box.htm "Display CAD Files Dialog Box"){#h131296
    .jumptemplate target="_self"}** dialog box, select the CAD type from
    the drop-down list.

3.  Enter the complete path of the folder containing the CAD files in
    the **Folder** field, or use **Browse** to locate the folder.

4.  Select one or more files for display from the **Available files**
    list.

5.  *Optional:*  Type the appropriate **Files of type**, or select it
    from the drop-down list if required to see/select the appropriate
    type of files in the **Available files** list.

6.  *Optional:* In the **Coordinate system file** field, type the
    complete path of the file to be used for all selected design files,
    or use **Browse** to locate the file.

7.  *Optional:* On the
    **[Advanced](advanced_tab_(display_cad_files).htm "Advanced Tab (Display CAD Files)"){#h131298
    .jumptemplate target="_self"}** tab, change the default CAD server
    schema output file by typing the complete path in the **Generated**
    **CAD server schema file** field, or use **Browse** to specify the
    file.

8.  *Optional:* Change the default connection name in the **Connection
    name** field.

9.  Accept the default **Display all levels/layers** display option, or
    select **Levels/Layers to display** and select the appropriate
    levels/layers in the **Levels/Layers** list.

10. Accept the default **Create a single legend entry for all selected
    levels/layers** option, or select **Create a separate legend entry
    for each selected level/layer**.

11. *Optional:* Uncheck the default checked **Do not create legend
    entries for empty levels/layers** check box.  The purpose of this
    check box is to specify whether or not to create legend entries for
    empty (no data/statistics) levels/layers.

12. *Optional:* Check/uncheck the **Display with native symbology**
    check box to specify whether or not to display the features with
    native symbology.

13. Click **OK**.

    The software creates a new CAD server schema file, a CAD server
    connection with that file, and feature classes based on the options
    set on the **Advanced** tab; and then (depending on your selection)
    it displays the features on the specified levels/layers in the
    active map window based on the options set on the **Advanced** tab.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If the GeoWorkspace options are
set to match the GeoWorkspace and default warehouse coordinate systems
when making the first connection, the GeoWorkspace coordinate system is
altered to match the coordinate system that you specify if there are no
connections in the GeoWorkspace and if a coordinate system file has been
specified.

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
| [Updating the Map Objects in All Map                                  |
| Windows](updating_the_map_objects_in_all_.htm){target="_self"}        |
|                                                                       |
| [Modifying Map Window                                                 |
| Properties](modifying_map_window_properties.htm){target="_self"}      |
|                                                                       |
| [Defining Display Properties for the Map                              |
| Window](defining_display_properties_for_.htm){target="_self"}         |
|                                                                       |
| [Getting WMS Feature Information](156502.htm){target="_self"}         |
|                                                                       |
| [WMS Get Feature Info Dialog Box](156503.htm){target="_self"}         |
+-----------------------------------------------------------------------+
