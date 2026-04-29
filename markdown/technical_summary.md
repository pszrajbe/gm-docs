### Technical Summary {#t121170 .heading3}

The Batch Plotting utility has two components, Compose and Select. The
Compose component generates new layout sheets based on a Layout template
and a plot shape or map extent definition.  A map extent definition is a
record set originating from a pre-defined plot shape feature class or
query. The Select component plots existing internal layout sheets that
have been constructed and stored in a GeoWorkspace, or external layout
sheets that have been exported as GeoMedia Layout Sheets (**\*.gls**).
Both components have a specific set of parameters associated with them
that can be saved to disk as a GeoMedia Batch Plotting file
(**\*.gbp**).

[Batch Plotting ( \*.gbp)
files](geomedia_batch_plotting_(.gbp)_file_format_-_xml_schema.htm "GeoMedia Batch Plotting (.gbp) File Format - XML Schema"){#h121171
.jumptemplate target="_self"} are XML files that can be loaded into the
graphical user interface, where you can make modifications, save the
files, or submit them for plotting or exporting. The parameters required
for composing a plot are completely different from the parameters
required for selecting sheets for plotting. However, both sets of
parameters will be saved as a GeoMedia Batch Plotting file (\*.**gbp**).

The graphical user interface varies based on the type of Batch Plotting
file being loaded. When the Batch Plotting Utility is started, the
default interface will be the interface that supports the Select
component. You can create a new Batch Plotting file by selecting **New
Sheet Selection** or **New Sheet Composition** from the **File**
pull-down menu or the toolbar. The user interface that appears varies to
accommodate the option selected. If you open an existing Batch Plotting
file, the software will determine what type of Batch Plotting file it is
(Select or Compose), and the appropriate user interface will be
displayed.

For the
[Select](create_a_new_select_batch_plotting_file.htm "Create a New Select Batch Plotting File"){#h121173
.jumptemplate target="_self"} component, you browse for the GeoWorkspace
that contains the internal layout sheets or browse for external GeoMedia
Layout Sheets to be plotted. The interface lists the available working
layout sheets, where you can select which sheets to plot. Background
sheets will not be listed in the treeview. The Select component supports
plotting internal and external layout sheets from multiple
GeoWorkspaces.

For the
[Compose](create_a_new_compose_batch_plotting_file.htm "Create a New Compose Batch Plotting File"){#h121182
.jumptemplate target="_self"} component, you browse for the GeoWorkspace
that contains the map data and browse for the Layout template that
contains layout frames used for positioning the map graphics.
Information obtained from the GeoWorkspace and Layout template populate
the rest of the interface, where you can then define the necessary
parameters for the composition.

When the map data and Layout template files have been defined, the
interface will be populated with available parameters obtained from each
of the input files. At a minimum, each layout sheet will contain a
**Base map** frame, where you must specify a map extent definition
(query or feature class), a named legend, a plot scale, and an attribute
(used for the sheet name/filename during processing). Additional options
available for the **Base map** include the ability to place a
cartographic grid.

Composition layouts support the placement of up to eleven maps per
layout sheet; one **Base map** and up to ten additional Overview or
Index maps. If multiple map frames are present in the Layout template,
some pre-processing of the Layout template is required. Map frames in
the Layout template are components of layout frame groups placed with
the **Insert Layout Frames** command.

When multiple layout frame groups are present in the Layout template,
the layout frame groups must be attributed so the software can
distinguish the difference between the map frames and can apply the
appropriate parameters to each. The map frame attribute is used to
determine which map layout frame in the Layout template designates a
particular type of map. Each unique map frame in the Layout template
must contain a unique user-defined attribute value, which is defined on
the **Group Properties** dialog box in the layout window.  The attribute
value can be any valid string of your choice. In terms of the map
frames, a distinction is made between a **Base map** and all other maps,
where each map type offers a different set of options. When multiple map
frames are present, you must indicate what type of map each map frame
represents - a Base map, an Overview map, an Adjoining index map, or a
Locator index map. If there is only a single map frame in the Layout
template, you are not required to attribute the map frame. The single
map frame will be used for the Base map.

Upon completion, you have the option of saving the Batch Plotting file
to disk, submitting it for plotting, or exporting the sheets to multiple
disk files.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When the workflow involves
exporting to GLS files, avoid using **special characters** (such as
commas) in the Named Legends.

During processing, the Batch Plotting environment supports [variable
text string
substitution](variable_text_string_substitution.htm "Variable Text String Substitution"){#h121201
.jumptemplate target="_self"}. There are three types of variable text
strings that are supported -- system variables, warehouse variables, and
GeoWorkspace variables. System variables include date and time.
Warehouse variables include information associated with the plot shape
feature class used to place the base map. GeoWorkspace variables include
information about the Base map being placed, such as scale and
projection parameters. Variable text strings are placed in the Layout
template as standard fields by using a unique syntax to identify it as a
variable text string. When the layout sheet is composed, the fields in
the layout sheet will be evaluated. When a variable text string is
encountered, the variable will be replaced with the appropriate
information obtained from the system, the plot shape feature class
(warehouse), or the GeoWorkspace. All original text symbology and
formatting will be maintained.

The [Command
Line](command_line_user_interface.htm "Command Line User Interface"){#h121248
.jumptemplate target="_self"} interface for the Batch Plotting Utility
will support printing and exporting the contents of the Batch Plotting
File.

+---------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                              |
|                                                                                       |
| [Overview of the Batch Plotting                                                       |
| Utility](overview_of_batch_plotting.htm){target="_self"}                              |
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
