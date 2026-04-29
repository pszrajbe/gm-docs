### Sheet Composition Dialog Box - Locator Index Map Tab {#t121246 .heading3}

The caption for the **Locator Index Map** tab matches its respective
attribute value listed in the **Map frames** table. If there is only a
single map frame in the Layout template, a **Locator Index Map** tab
will not be displayed. The **Locator Index Map** tab provides the
available options for defining the parameters for the composition of the
Locator Index map. There may be up to ten **Overview Map** or **Index
Map** tabs, where the order and caption for each of the tabs matches the
attribute values found in the **Map frames** table on the **General**
tab. These additional tabs are not enabled until their respective entry
has been designated as an Adjoining Index Map, Locator Index Map, or
Overview Map on the **General** tab.

![](o310657.png){#f310657 .hgdalloutputslinkedgeomediatemplate
height="744" width="573" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**What is a locator index map?**

Select this option to see a Help topic explaining the concept of a
Locator Index map. A Locator Index map illustrates where the layout
sheet\'s Base map resides within a selected feature instance within the
overview. For example, it could highlight the section in which your
parcel falls within the public land survey sections and could show the
county boundary (as an additional index feature) superimposed over the
index. It could also be used in a more general way. For example, you
could show the entire U.S. with state borders, and you could highlight
the state containing a particular county you designated as the Base map.
It is usually shown as a miniature overview image in a small frame with
less detail. The illustration to the right of the [What is a locator
index
map?](what_is_a_locator_index_map_.htm "What is a locator index map?"){#h121214
.jumptemplate target="_self"} option provides an example preview of a
typical Locator Index map.

**Extent of map defined by**

Select a feature class or query from the pull-down list that defines the
geographic extent of your Locator Index map. This is also referred to as
a plot shape definition. The Base map's extent is generally smaller than
the Locator Index map's extent, and usually inside. When the map extent
is defined, the **Filter** option is enabled.

**Filter**

Optionally, select the **Filter** option to create a new query. This
opens the standard **Filter** dialog box. The caption on the dialog box
will read "\<map extent feature class or query name\> Filter". Queries
produced on the **Filter** dialog box will be temporary, for the sole
purpose of Batch Plotting. They will not be saved in the GeoWorkspace.

**When the extent is defined by a geometry collection group**

Provides the ability to specify how the graphic extent of the Locator
Index Map is defined when geometry collections are encountered within
the plot shape record. The default setting is the **Use largest geometry
in collection** option.

**Use largest geometry in collection**

When the Use largest geometry in collection option is selected, the
largest polygon in the collection is used to generate the map extent.
All other polygons in the collection are omitted.

**Use all geometries in collection**

When the **Use all geometries in collection option** is selected, all of
the polygons within the geometry collection will be included within the
map extent.

**Content of Map defined by (named legend)**

Select a **Named legend** definition from the pull-down list of
available named legends. The **Named legend** is responsible for
determining map content (through warehouse connections) and the
symbology for each of the map\'s features placed in the layout sheet.

**Generate index feature that contains the base map from:**

Select an index feature that contains the Base map.  Unlike the Overview
map that displays the Base map geographic extent within the Overview
map's geographic extent, the Locator Index map displays a feature
instance from the selected map extent feature class or query (of the
Locator Index) that the Base map is contained "within".

**Style (1)**

Select the **Style** option to open the **Style definition** dialog box,
which allows you to specify the Area boundary and Area fill styles for
the first index feature being added to the Locator Index map.

**Generate additional index feature from:**

Check this option to select a second index feature containing the Base
map to display in the Locator Index map.

**Style (2)**

Select the **Style** option to open the **Style definition** dialog box,
which allows you to specify the Area boundary and Area fill styles for
the second index feature being added to the Locator Index map.

**Plot scale**

There is no option for plot scale. All Locator Index maps will be placed
in the map frames as \"fit to frame.\"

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
