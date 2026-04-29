### Attribute SmartFrame Groups in Layout Templates {#t121266 .heading3}

The Compose component supports the placement of multiple maps in a
layout sheet, such as a Base map, an Overview map, and so forth. Each
map being processed in the Layout template generally has its own unique
set of parameters such as the plot extent and a Named Legend. Therefore,
if there is more than one map in the Layout template, it is necessary to
uniquely identify each layout frame group to ensure that Batch Plotting
assigns the appropriate parameters to each map. Uniquely identifying
layout frame groups is accomplished by assigning a map frame name
attribute to the layout frame group. When placing layout frames using
the **Insert Layout Frames** command, an attribute is automatically
attached to each layout frame group as it is placed. This attribute can
be accessed by selecting **Properties** from the right mouse menu when
the layout frame group is selected. The [Group
Properties](group_properties_dialog_box.htm "Group Properties Dialog Box"){#h121184
.jumptemplate target="_self"} dialog box will appear. For the selected
group, it displays general information such as the number of items
contained, whether or not the group is nested within another group, or
if it contains nested groups. For Batch Plotting, there is a **Map Frame
Name** field that allows you to uniquely identify the layout frame
group. The name identified in this field will later appear in the Batch
Plotting user interface.

1.  Open a GeoWorkspace, and construct a Layout template that contains
    layout graphics (borders, title, logos, and so forth).
2.  Place layout frames using the **Insert Layout Frames** command.
3.  Select the layout frame group. On the right mouse menu, select
    **Properties** to open the [Group
    Properties](group_properties_dialog_box.htm "Group Properties Dialog Box"){#h121184_2
    .jumptemplate target="_self"} dialog box.
4.  In the **Map frame** **name** field, type a unique name.
5.  Click **OK**.
6.  Export the Layout template to a .**glt** file using the **Export
    Layout** command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} It is not required that you
attribute a layout frame group when it is the only layout frame group in
the Layout template.

+---------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                              |
|                                                                                       |
| [Overview of the Batch Plotting                                                       |
| Utility](overview_of_batch_plotting.htm){target="_self"}                              |
|                                                                                       |
| [Technical Summary](technical_summary.htm){target="_self"}                            |
|                                                                                       |
| [Create a New Select Batch Plotting                                                   |
| File](create_a_new_select_batch_plotting_file.htm){target="_self"}                    |
|                                                                                       |
| [Create a New Compose Batch Plotting                                                  |
| File](create_a_new_compose_batch_plotting_file.htm){target="_self"}                   |
|                                                                                       |
| [Create New Layout Sheets that Follow a Linear                                        |
| Network](creating_new_layout_sheets_that_follow_a_linear_network.htm){target="_self"} |
|                                                                                       |
| [Load an Existing Batch Plotting                                                      |
| File](load_an_existing_batch_plotting_file.htm){target="_self"}                       |
|                                                                                       |
| [Modify an Existing Batch Plotting                                                    |
| File](modify_an_existing_batch_plotting_file.htm){target="_self"}                     |
|                                                                                       |
| [Export Batch Plotting Files to Disk                                                  |
| Files](export_batch_plotting_files_to_disk_files.htm){target="_self"}                 |
|                                                                                       |
| [Print a Batch Plotting File](print_a_batch_plotting_file.htm){target="_self"}        |
|                                                                                       |
| [Command Line User Interface](command_line_user_interface.htm){target="_self"}        |
|                                                                                       |
| [Variable Text String                                                                 |
| Substitution](variable_text_string_substitution.htm){target="_self"}                  |
|                                                                                       |
| [GeoMedia Batch Plotting (.gbp) File Format - XML                                     |
| Schema](geomedia_batch_plotting_(.gbp)_file_format_-_xml_schema.htm){target="_self"}  |
|                                                                                       |
| [Sheet Selection Dialog Box](sheet_selection_dialog_box.htm){target="_self"}          |
|                                                                                       |
| [Sheet Composition Dialog Box](sheet_composition_dialog_box.htm){target="_self"}      |
|                                                                                       |
| [Sheet Composition Dialog Box - General                                               |
| Tab](sheet_composition_dialog_box_-_general_tab.htm){target="_self"}                  |
|                                                                                       |
| [Sheet Composition Dialog - Base Map                                                  |
| Tab](sheet_composition_dialog_box_-_base_map_tab.htm){target="_self"}                 |
|                                                                                       |
| [Sheet Composition Dialog Box - Overview Map                                          |
| Tab](sheet_composition_dialog_box_-_overview_map_tab.htm){target="_self"}             |
|                                                                                       |
| [Sheet Composition Dialog Box - Locator Index Map                                     |
| Tab](sheet_composition_dialog_box_-_locator_index_map_tab.htm){target="_self"}        |
|                                                                                       |
| [Sheet Composition Dialog Box - Adjoining Index Map                                   |
| Tab](sheet_composition_dialog_box_-_adjoining_index_map_tab.htm){target="_self"}      |
|                                                                                       |
| [Group Properties Dialog Box](group_properties_dialog_box.htm){target="_self"}        |
|                                                                                       |
| [Print Dialog Box](print_dialog_box.htm){target="_self"}                              |
|                                                                                       |
| [Settings Dialog Box](settings_dialog_box_batchplotting.htm){target="_self"}          |
|                                                                                       |
| [Export Options Dialog                                                                |
| Box](export_options_dialog_box_batchplotting.htm){target="_self"}                     |
|                                                                                       |
| [Export Browse for Folder Dialog                                                      |
| Box](export_browse_for_folder_dialog_box.htm){target="_self"}                         |
|                                                                                       |
| [Supporting Topics](121275.htm){target="_self"}                                       |
|                                                                                       |
| [About Hexagon](573725.htm){target="_self"}                                           |
|                                                                                       |
| [Product Documentation Copyright and Terms of Use](759985.htm){target="_self"}        |
+---------------------------------------------------------------------------------------+
