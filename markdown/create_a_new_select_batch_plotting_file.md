### Create a New Select Batch Plotting File {#t121174 .heading3}

The Select component allows you to print or to export selected layout
sheets. These sheets can consist of internal sheets that are stored in a
GeoWorkspace or external sheets that have been exported as GeoMedia
layout sheets.

1.  Construct [![](arrowright.gif){#i121175 .expandicon
    border="0"}internal](javascript:toggleBlock('121175') "internallayoutsheet"){#h121175
    .expandingblocktemplate target="_self"} or
    [![](arrowright.gif){#i121177 .expandicon
    border="0"}external](javascript:toggleBlock('121177') "externallayoutsheet"){#h121177
    .expandingblocktemplate target="_self"} layout sheets that are ready
    for plotting.

    ::: {#d121177 .expandingblock style="display:none"}
    External sheets are those sheets that have been built in the layout
    window and have been exported to disk as GeoMedia Layout Sheets (or
    ****.gls**** files). They are not stored in the GeoWorkspace.
    :::

    ::: {#d121175 .expandingblock style="display:none"}
    Internal layout sheets are those sheets that have been built in the
    layout window and are listed as sheets. They are stored in the
    GeoWorkspace.
    :::

2.  Select **GeoMedia Desktop 2023 \> Batch Plotting** from **Start**
    menu to display the [Sheet Selection Dialog
    Box](sheet_selection_dialog_box.htm "Sheet Selection Dialog Box"){#h121179
    .jumptemplate target="_self"} dialog, which is the default dialog
    for the Batch Plotting utility.

3.  Browse for a GeoWorkspace that contains internal layout sheets by
    selecting the **Add** option. On the **Open** dialog box, select
    GeoWorkspace (**\*.gws**) as the **Files of Type,** and select the
    desired GeoWorkspace.

    OR

    Browse for external layout sheets by selecting the **Add** option.
     On the **Open** dialog box, select GeoMedia Layout Sheets
    (**\*.gls**) as the **Files of Type,** and select the desired
    GeoMedia layout sheet.

4.  After the GeoWorkspace has been loaded, all working sheets resident
    in the GeoWorkspace will appear by their sheet name in the
    **Available sheets by GeoWorkspace** treeview.

    After a GeoMedia Layout Sheet has been loaded, it will also appear
    in the **Available sheets by GeoWorkspace** treeview, appearing as a
    sheet under the originating GeoWorkspace, listing the file name or
    sheet name.

5.  To remove a GeoWorkspace from the **Available sheets by
    GeoWorkspace** treeview, highlight the desired GeoWorkspace and
    select **Remove**. To remove individual GeoMedia Layout Sheets from
    the **Available sheets by GeoWorkspace** treeview, highlight the
    desired GeoMedia Layout Sheet, and select **Remove**. (You can also
    remove a GeoWorkspace or GeoMedia Layout Sheet from the **Available
    sheets by GeoWorkspace** by highlighting it and pressing the Delete
    key.) You cannot remove internal layout sheets listed in the
    **Available sheets by GeoWorkspace** treeview.

6.  To add a single internal or external layout sheet or a single
    GeoWorkspace to the **Selected sheets by GeoWorkspace** treeview,
    highlight the desired layout sheet or GeoWorkspace in the
    **Available sheets by GeoWorkspace** treeview, and select the
    **single down-arrow.** To add all entries listed in the **Available
    sheets by GeoWorkspace** treeview to the **Selected sheets by
    GeoWorkspace** treeview, select the **double down- arrow**. (You can
    also add a sheet or GeoWorkspace by double-clicking it in the
    treeview. However, multi-select operations are not supported.)

7.  To remove a single layout sheet or a GeoWorkspace listed in the
    **Selected sheets by GeoWorkspace** treeview, highlight the layout
    sheet or GeoWorkspace to remove and select the **single up-arrow.**
    To remove all of the entries listed in the **Selected sheets by
    GeoWorkspace** treeview, select the **double up- arrow**. (You can
    also remove a sheet or GeoWorkspace by double clicking it in the
    treeview.)

8.  To load additional sheets from another GeoWorkspace, select the
    **Add** option, and load another GeoWorkspace.

    OR

    To load additional external GeoMedia Layout Sheets, select the
    **Add** option, and load another GeoMedia Layout Sheet.

9.  Repeat Steps 3 through 8 as necessary.

10. From the **File** pull-down menu, select **Save**, and type the
    desired filename.

+---------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                              |
|                                                                                       |
| [Overview of the Batch Plotting                                                       |
| Utility](overview_of_batch_plotting.htm){target="_self"}                              |
|                                                                                       |
| [Technical Summary](technical_summary.htm){target="_self"}                            |
|                                                                                       |
| [Attribute SmartFrame Groups in Layout                                                |
| Templates](attributing_smartframe_groups_in_layout_templates.htm){target="_self"}     |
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
