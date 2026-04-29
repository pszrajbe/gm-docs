### Sheet Composition Dialog Box - General Tab {#t121191 .heading3}

The **General** tab allows you to select the GeoWorkspace and the Layout
template, and to define the **Map** type and **Display boundary** status
for each of the available Map frames found in the Layout template. When
the Map type has been defined and a Map frame is selected, an example
preview of the Map type is displayed to the right of the Map frames
table. In addition, the location of the map frame within the template is
displayed in the Template preview. When the **Display boundary** option
is unchecked, the boundary definition defined in the Layout template
will be turned off during the composition. In addition, you can specify
whether or not to use spatial filters during the composition by checking
the **Apply spatial filter dynamically** option. When this option is
checked, a dynamic spatial filter will be calculated and applied for
each base map during the composition, which reduces processing times and
improves memory management on large datasets.

![](o310654.png){#f310654 .hgdalloutputslinkedgeomediatemplate
height="744" width="573" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**GeoWorkspace**

Defines the GeoWorkspace to be used for the layout sheet composition.

**GeoWorkspace Browse**

Select this option to open the **Open** dialog box, where the default
folder is the GeoWorkspace folder as defined in **Tools \> Options \>
File Locations**.  The selected GeoWorkspace appears in the
**GeoWorkspace** field.

**Layout template**

Defines the Layout template to be used for the layout sheet composition.

**Layout template Browse**

Select this option to open the **Open** dialog box, where the default
folder is the Layout template folder as defined in **Tools \> Options \>
File** **Locations**. The selected Layout template appears in the
**Layout template** field.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This option is disabled until a
GeoWorkspace has been loaded.

**Map frames**

This read-only column in the **Map frames** table contains a list of the
names of the map frames found in the Layout template.

For each **Map frame** found, a tab is displayed, where the caption for
each tab matches the attribute value in the **Map frames** table.

**Map type**

This column in the **Map frames** table contains a pull- down list for
each row in the table. The pull-down list allows you to specify what
type of map corresponds with the map frame. Each of the newly added tabs
will be disabled until you specify whether the map frame is a [Base
Map](what_is_a_base_map_.htm "What is a base map?"){#h121193
.jumptemplate target="_self"}, [Overview
Map](what_is_an_overview_map_.htm "What is an overview map?"){#h121205
.jumptemplate target="_self"}, [Locator Index
Map](what_is_a_locator_index_map_.htm "What is a locator index map?"){#h121214
.jumptemplate target="_self"} or [Adjoining Index
Map](what_is_an_adjoining_index_map_.htm "What is an adjoining index map?"){#h121222
.jumptemplate target="_self"} by selecting from the pull-down list under
**Map type**.

**Display boundary**

This column in the Map frames table contains a check box for each row in
the table, providing the user the ability to turn on/off the map frame
boundary specified in the Layout template.

**Map type preview**

Displays an example preview that portrays the type of map selected. As
you identify the map frame type for each entry in the **Map frames**
table, the **Map type** preview displays the appropriate preview, and
the corresponding tab will be enabled.

**Template preview**

Displays a preview of the location of each map frame found in the Layout
template. The preview maintains the aspect ratio of the paper
orientation (Landscape or Portrait) and displays the outline of the page
layout with a black outline. Frames displayed will only include the map
frames found in the Layout template defined. Map frames displayed in the
preview appear as a blue outline. As you select an entry in the **Map
frames** table, the map frame in the template preview that corresponds
with the selected entry appears as a filled red outline with pink fill.
This allows you to determine which map frame selected in the table is
associated with a particular map frame in the Layout template.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} All layout graphics (borders,
text, and so forth) and associated marginalia layout frames (Legend,
Scale Bar, North Arrow) are suppressed in the preview.

**Apply spatial filter dynamically check box**

Provides the option to dynamically apply spatial filters during
processing. Spatial filters are calculated based on the geometry of the
base map feature's plot shape extent, and are applied dynamically for
each layout sheet being composed. The legend entries of all associated
maps (Overview, Locator Index, and Adjoining Index) are defined as
Spatial Filter Reference Features to prevent any loss of data in their
respective views.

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
| [Sheet Selection Dialog Box](sheet_selection_dialog_box.htm){target="_self"}          |
|                                                                                       |
| [Sheet Composition Dialog Box](sheet_composition_dialog_box.htm){target="_self"}      |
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
