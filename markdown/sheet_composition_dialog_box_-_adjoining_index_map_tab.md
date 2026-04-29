### Sheet Composition Dialog Box - Adjoining Index Map Tab {#t121242 .heading3}

The caption for the **Adjoining Index Map** tab matches its respective
attribute value listed in the **Map frames** table. If there is only a
single map frame in the Layout template, an **Adjoining Index Map** tab
will not be displayed. The **Adjoining Index Map** tab provides the
available options for defining the parameters for the composition of the
Adjoining Index map. There may be up to ten **Overview Map** or **Index
Map** tabs, where the order and caption for each of the tabs matches the
attribute values found in the **Map frames** table on the **General**
tab. These additional tabs are not enabled until their respective entry
has been designated as either an Adjoining Index Map, Locator Index Map,
or Overview Map on the **General** tab.

![](o310658.png){#f310658 .hgdalloutputslinkedgeomediatemplate
height="744" width="573" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**What is an adjoining index map?**

Select this option to see a Help topic explaining the concept of an
Adjoining Index map. An Adjoining Index map can be an adjoining sheets
diagram used to illustrate the relationship of an index feature and its
adjacent features. An example of this would be to portray a highlighted
section (a one mile square specific to U.S. public land surveys) that
contains the Base map and that displays all of the adjoining sections
within a given distance.  As another example, it could be used in a more
general way to show the counties surrounding a particular highlighted
county that contains the Base map. The index feature can be the Base map
or a feature that contains the Base map. It is usually shown as a
miniature overview image in a small frame with less detail. The
illustration to the right of the [What is an adjoining index
map?](what_is_an_adjoining_index_map_.htm "What is an adjoining index map?"){#h324019
.jumptemplate target="_self"} option provides an example preview of a
typical Adjoining Index map.

**Extent of map defined by**

Select a feature class or query from the pull-down list that defines the
geographic extent of your Adjoining Index Map. This is also referred to
as a plot shape definition. When the map extent is defined, the
**Advanced** option is enabled.

**Advanced**

Optionally, select this option to open the **Map Extent Advanced
Properties** dialog box, which allows you to specify the distance and
units necessary to increase the geographic extent of the Adjoining Index
Map.

The Adjoining Index Map definition produces a dynamic geographic extent,
which is based on the spatial relationship of the base map extent
relative to the Adjoining Index Map extent and which changes for each
sheet processed. This is based on the combined settings defined for the
Adjoining Index map extent feature and the **Adjusted map extent -
Include all features that are within a distance of** settings on the
**Map Extent Advanced Properties** dialog box.

**When the extent is defined by a geometry collection group**

Provides the ability to specify how the graphic extent of the Overview
Map is defined when geometry collections are encountered within the plot
shape record. The default setting is the **Use largest geometry in
collection** option.

**Use largest geometry in collection**

When the **Use largest geometry in collection** option is selected, the
largest polygon in the collection is used to generate the map extent.
All other polygons in the collection are omitted.

**Use all geometries in collection**

When the **Use all geometries in collection** option is selected, all of
the polygons within the geometry collection will be included within the
map extent.

**Content of Map defined by (named legend)**

Select a **Named legend** definition from the pull-down list of
available named legends. The **Named legend** is responsible for
determining map content (through warehouse connections) and symbology
for each of the map\'s features placed in the layout sheet.

**Define style of index feature being added to adjoining index map**

Select the **Style** option to open the **Style definition** dialog box,
which allows you to specify the Area boundary and Area fill styles for
the index feature being added to the Adjoining Index Map.

**Plot scale**

There is no option for plot scale. All Adjoining Index maps will be
placed in the map frames as \"fit to frame.\"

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
