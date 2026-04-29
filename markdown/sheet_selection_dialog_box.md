### Sheet Selection Dialog Box {#t121180 .heading3}

Select **GeoMedia Desktop 2023 \> \> Batch Plotting** from **Start**
menu to display the **Sheet Selection** dialog box, which is the default
dialog box for the Batch Plotting Utility. It contains the parameters
necessary for the Select workflow, which allows you to plot selected
internal or external layout sheets from multiple GeoWorkspaces in a
batch process.

### Dialog Box Options {#dialog-box-options .heading3}

**Add**

Allows you to add a GeoWorkspace or a GeoMedia layout sheet to the
**Available sheets by GeoWorkspace** treeview. Selecting this option
invokes the **Open** dialog box, which supports muilti-select operations
enabling you to \<Ctrl+select\> or \<Shift+select\> to choose one or
more files at a time. The default folder is the GeoWorkspace directory
as defined in **Tools \> Options \> File Locations**.

**Remove**

This option is only enabled when a GeoWorkspace or GeoMedia layout sheet
has been selected in the **Available sheets by GeoWorkspace** treeview
or in the **Selected sheets by GeoWorkspace** treeview. When you select
the **Remove** option, the selected GeoWorkspace or GeoMedia layout
sheet is removed from both treeviews.

![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} As a shortcut for the
**Remove** option, press the Delete key when a GeoWorkspace or GeoMedia
layout sheet is highlighted.

**Refresh Sheets**

This option is only enabled when there is a GeoWorkspace defined in the
**Available sheets by GeoWorkspace** treeview or the **Selected sheets
by GeoWorkspace** treeview. When you click the **Refresh Sheets**
option, each GeoWorkspace listed in both treeviews will be opened to
determine if the layout sheets listed in the Batch Plotting file are
synchronized with the GeoWorkspace listed. If there are new layout
sheets available in the GeoWorkspace that do not appear in either of the
treeviews, these new layout sheets will be added to the **Available
sheets by GeoWorkspace** treeview. If there are sheets listed in the
**Selected sheets by GeoWorkspace** treeview that are no longer in the
GeoWorkspace, they will be removed from the **Selected sheets by
GeoWorkspace** treeview.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} During the refresh process, this
command will only update the status of the internal sheets within the
GeoWorkspace. This action may produce new duplicate sheet names or
eliminate previous duplicates with any GeoMedia layout sheets listed.
Therefore, whenever this command is activated, the software evaluates
the sheet names to determine the current status of sheet name
duplicates, adding new suffixes if necessary, removing suffixes that are
no longer needed, and re-ordering the suffix increments as necessary.

**Available Sheets by GeoWorkspace (treeview)**

Provides a list of the GeoWorkspaces and their internal and external
layout sheets that have been loaded.  When a GeoWorkspace is initially
loaded, all of the working sheets in the layout window are displayed in
the list, visible and hidden.  Background sheets are not listed. The
order of the internal sheets listed in the GeoWorkspace is based on the
logical sheet number as defined in the **Layout Window Properties**
dialog box in GeoMedia. External GeoMedia layout sheets will be listed
under their originating GeoWorkspace. Internal sheets will appear in the
list followed by external sheets.

**Selected Sheets by GeoWorkspace (treeview)**

Provides a list of selected GeoWorkspaces and their layout sheets.
GeoWorkspaces and their layout sheets are ordered sequentially as you
select them. Internal sheets appear in the list followed by external
sheets.

**Single down-arrow**

This option allows you to add a single GeoWorkspace or a single layout
sheet at a time, and it is only enabled when a layout sheet or
GeoWorkspace is highlighted in the **Available sheets by GeoWorkspace**
treeview. As GeoWorkspaces or layout sheets are added, they are moved
from the **Available sheets by GeoWorkspace** treeview down to the
**Selected sheets by GeoWorkspace** treeview.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} As a shortcut for the **Single
down-arrow** option, double-click on a GeoWorkspace or sheet in the
**Available sheets by GeoWorkspace** treeview.

**Double down-arrow**

This option allows you to add all of the GeoWorkspaces and their layout
sheets in a single step, and it is only enabled when there is a
GeoWorkspace listed in the **Available sheets by GeoWorkspace**
treeview. When the GeoWorkspaces are added, they are moved, along with
their layout sheets, from the **Available sheets by GeoWorkspace**
treeview down to the **Selected sheets by GeoWorkspace** treeview.

**Single up-arrow**

This option allows you to remove a single GeoWorkspace or a single
layout sheet at a time, and it is only enabled when a layout sheet or
GeoWorkspace is highlighted in the **Selected sheets by GeoWorkspace**
treeview. As GeoWorkspaces or layout sheets are removed, they are moved
from the **Selected sheets by GeoWorkspace** treeview back up to the
**Available sheets by GeoWorkspace** treeview.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} As a shortcut for the **Single
up-arrow** option, double-click on a GeoWorkspace or layout sheet in the
**Selected sheets by GeoWorkspace** treeview.

**Double up-arrow**

This option allows you to remove all of the GeoWorkspaces and their
layout sheets in a single step, and it is only enabled when there is a
GeoWorkspace listed in the **Selected sheets by GeoWorkspace** treeview.
When the GeoWorkspaces are removed, they are moved, along with their
layout sheets, from the **Selected sheets by GeoWorkspace** treeview
back up to the **Available sheets by GeoWorkspace** treeview.

**Apply spatial filter dynamically check box**

Provides the option to dynamically apply spatial filters during
processing. Spatial filters are calculated based on the geometry of the
feature's plot shape extent, and are applied dynamically for each layout
sheet being processed. To the legend entries of all associated maps
(Overview, Locator Index, and Adjoining Index) are also applied spatial
filters calculated by the range of the map.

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
