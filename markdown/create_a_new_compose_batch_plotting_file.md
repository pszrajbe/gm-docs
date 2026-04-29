### Create a New Compose Batch Plotting File {#t121183 .heading3}

The ****Compose**** component allows you to print or to export new
layout sheets based on a Layout template and assorted map definitions
stored in a GeoWorkspace.

In the GeoWorkspace, define plot shapes and named legends as necessary.
If there are multiple layout frame groups in the Layout template, define
the map frame name attribute for each of the layout frame groups in the
template.

1.  Open a GeoWorkspace in GeoMedia. Digitize plot shape features that
    define the geographic extent of the desired Base maps and any other
    maps (Overview map, Index map, and so forth).

2.  *Optional:* Create a plot shape query for the Base map and/or the
    other maps.

3.  Generate a ****Named Legend**** that contains the feature content
    for the map and the symbology definitions of its features for each
    of the map types.

4.  *Optional:* Invoke the ****Scale Bar Properties**** dialog box in
    the map window. Specify desired settings for the Scale Bar, and
    select ****Save as Default****.

5.  *Optional:* Invoke the ****North Arrow Properties**** dialog box in
    the map window. Specify desired settings for the North Arrow and
    select ****Save as Default****.

6.  *Optional:* Invoke the ****Insert Cartographic Grid**** command in
    the layout window. Specify desired parameters for the grid and
    select ****Save As****. Navigate to the desired folder, and type a
    name for the ****Cartographic Grid Definition**** file.

7.  Construct a Layout template that contains layout frame groups using
    the ****Insert Layout Frames**** command. If the template contains
    multiple map frames, populate the ****Map Frame Name**** attribute
    with a unique attribute value on the [Group
    Properties](group_properties_dialog_box.htm "Group Properties Dialog Box"){#h121184
    .jumptemplate target="_self"} dialog box.

8.  Export the layout sheet to a GeoMedia Layout Template (*\*.glt*)
    file, and exit GeoMedia.

9.  Select ****GeoMedia Desktop 2023 \> Batch Plotting**** from
    **Start** menu.

10. From the ****File**** pull-down menu, select ****New Sheet
    Composition****, which brings up the **[Sheet
    Composition](sheet_composition_dialog_box.htm "Sheet Composition Dialog Box"){#h121187
    .jumptemplate target="_self"}** [dialog
    box](sheet_composition_dialog_box.htm "Sheet Composition Dialog Box"){#h121187_2
    .jumptemplate target="_self"}.

11. For the GeoWorkspace definition, on the ****General Tab,**** select
    the GeoWorkspace ****Browse**** option, and choose a GeoWorkspace.

12. For the Layout template definition, on the ****General Tab,****
    select the Layout template ****Browse**** option, and choose a
    Layout template.

    Once the Layout template has been loaded, each map frame found in
    the template is listed in the ****Map frames**** table under the
    ****Map frames**** column, and a new tab is added to the user
    interface for each map frame entry. The name on each new tab is the
    same as the name listed in the ****Map frames**** table. In
    addition, a preview of the template is displayed. As you select a
    map frame entry in the ****Map frames**** table, the preview
    highlights the corresponding layout frame in the template. At this
    point it is necessary to identify what type of map (Base map,
    Overview map, and so forth) is represented for each of the map
    frames listed. As each entry is identified, the appropriate
    parameters are defined on its corresponding tab, and the tab is
    enabled.

    For each map frame listed in the Map frames table:

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The following five steps are
required only when there are multiple map frames.

1.  On the
    **[General](sheet_composition_dialog_box_-_general_tab.htm "Sheet Composition Dialog Box - General Tab"){#h121190
    .jumptemplate target="_self"}** **** tab, select the map frame to be
    used as the base map in the ****Map frames**** table. Select
    ****Base Map**** from the pull-down list under ****Map type****.
2.  On the ****General**** tab, select the map frame to be used as an
    overview map in the ****Map frames**** table. Select ****Overview
    Map**** from the pull-down list under ****Map Type****.
3.  On the ****General**** tab, select the map frame to be used as an
    adjoining index map in the ****Map frames**** table. Select
    ****Adjoining Index Map**** from the pull-down list under ****Map
    Type****.
4.  On the ****General**** tab, select the map frame to be used as a
    locator index map in the ****Map frames**** table.  Select
    ****Locator Index Map**** from the pull-down list under ****Map
    Type****.
5.  *Optional*: On the ****General**** tab, for each of the map frames
    listed, uncheck the ****Display Boundary**** option. This will
    ensure that the map frame boundary defined in the layout template
    will not be displayed in the final composition.

``` preformatted-small
```

Using Spatial Filters during processing:

1.  *Optional*: On the ****General**** tab, check ****Apply spatial
    filter dynamically**** to specify that a spatial filter based on the
    Base Map extent will be applied during processing.

``` preformatted
```

For the base map:

1.  Select the tab that has been designated for the **[Base
    Map](sheet_composition_dialog_box_-_base_map_tab.htm "Sheet Composition Dialog - Base Map Tab"){#h121231
    .jumptemplate target="_self"}**. This will be the tab whose map
    frame name has been identified as the ****Base Map**** in the
    ****Map type**** column on the ****General**** tab.
2.  For detailed illustration, select the ****What is a base map?****
    button.
3.  Identify the plot shape feature that will define the map extent by
    selecting an existing query or feature class from the pull-down list
    under ****Extent of map defined by****.
4.  *Optional*: To further refine the map extent feature definition,
    select the map extent ****Filter**** option.
5.  *Optional*: Check Map extent defines a geographic quadrangle to
    specify that the base map neatline is calculated using the
    Geographic Frame method for the map extent instead of Existing
    Shape, using the upper-left and lower-right corners of each plot
    shape record to define the geographic quadrangle.
6.  To indicate the preferred method for specifying the plot shape
    extent when geometry collections are encountered in the plot shape
    record, select ****Use largest geometry in collection**** or select
    ****Use all geometries in collection****.
7.  Under ****Select attribute to be used for file name or sheet
    name****, specify an attribute. This will be used for determining
    unique sheet names/filenames.
8.  Under ****Content of map defined by (named legend)****, define the
    map content by choosing an available named legend.
9.  To define the plot scale, select ****User- defined,**** and type a
    plot scale or select the ****Fit to frame**** option.
10. Define the map rotation by selecting an item from the ****Angle
    \[deg\]**** drop-down list, or type a value.
11. *Optional*: Check the ****Place cartographic grid**** check box, and
    ****Browse**** to select and load the desired cartographic grid
    definition file.

``` preformatted
```

For each overview map:

1.  Select the tab that has been designated for the [Overview
    Map](sheet_composition_dialog_box_-_overview_map_tab.htm "Sheet Composition Dialog Box - Overview Map Tab"){#h121238
    .jumptemplate target="_self"}****.**** This will be the tab whose
    map frame name has been identified as an ****Overview Map**** in the
    ****Map type**** column on the ****General**** tab.

2.  For a detailed illustration, select the ****What is an overview
    map?**** button.

3.  Identify the plot shape feature that will define the map extent by
    selecting an existing query or feature class from the pull-down list
    under ****Extent of map defined by****.

4.  *Optional*: To further refine the map extent feature definition,
    select the map extent ****Filter**** option.

    To indicate the preferred method for specifying the plot shape
    extent when geometry collections are encountered in the plot shape
    record, select ****Use largest geometry in collection**** or select
    ****Use all geometries in collection****.

5.  Define the map content by choosing an available named legend from
    the pull-down under ****Content of map defined by (named
    legend)****.

6.  Select the ****Style**** option to specify the Area boundary and
    Area fill styles for the Base map feature being added to the
    Overview map, or accept the defaults.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} In regard to plot scale, all
Overview maps will be placed in the map frames as \"fit to frame.\"

For each adjoining index map:

1.  Select the tab that has been designated for the [Adjoining Index
    Map](sheet_composition_dialog_box_-_adjoining_index_map_tab.htm "Sheet Composition Dialog Box - Adjoining Index Map Tab"){#h121241
    .jumptemplate target="_self"}. **** This **** will be the tab whose
    map frame name has been identified as an ****Adjoining Index Map****
    in the ****Map type**** column on the ****General**** tab.
2.  For a detailed illustration, select the ****What is an adjoining
    index map?**** button.
3.  Identify the feature to index by selecting an existing query or
    feature class from the pull-down list under ****Extent of map
    defined by****. The feature at the center of the index will be the
    feature instance that contains the Base map.
4.  *Optional*: Select the ****Advanced**** option. Expand the map
    extent definition of the adjoining Index map by typing a distance in
    the ****Adjust map extent to include all features that are within a
    distance of**** field, and select the appropriate ground unit.
5.  To indicate the preferred method for specifying the plot shape
    extent when geometry collections are encountered in the plot shape
    record, select ****Use largest geometry in collection**** or select
    ****Use all geometries in collection****.
6.  Define the map content by choosing an available named legend from
    the pull-down under ****Content of map defined by (named
    legend)****.
7.  Select the ****Style**** option to specify the Area boundary and
    Area fill styles for the index feature being added to the adjoining
    index map, or accept the defaults.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} In regard to plot scale, all
adjoining index maps will be placed in the map frames as \"fit to
frame.\"

For each locator index map:

1.  Select the tab that has been designated for the [Locator Index
    map](sheet_composition_dialog_box_-_locator_index_map_tab.htm "Sheet Composition Dialog Box - Locator Index Map Tab"){#h121245
    .jumptemplate target="_self"}. This will be the tab whose map frame
    name has been identified as a Locator Index Map in the ****Map
    type**** column on the ****General**** tab.

2.  For a detailed illustration, select the ****What is a locator index
    map?**** button.

3.  Define the map extent by selecting an existing query or feature
    class under ****Extent of map defined by****.

4.  *Optional*: To further refine the map extent feature definition,
    select the map extent ****Filter**** option.

5.  To indicate the preferred method for specifying the plot shape
    extent when geometry collections are encountered in the plot shape
    record, select ****Use largest geometry in collection**** or select
    ****Use all geometries in collection****.

6.  Define the map content by choosing an available named legend from
    the pull-down under ****Content of map defined by (named
    legend)****.

7.  Define the index definition by selecting an index feature that
    contains the Base map from the pull-down list under ****Generate
    index feature that contains the base map from****. Define the
    desired symbology by selecting the ****Style**** option.

8.  Optional: Add another index feature by checking the ****Generate
    another index feature from**** option. Select the second feature
    that contains the Base map, and define the desired symbology by
    selecting the ****Style**** option.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} In regard to plot
    scale, all adjoining index maps will be placed in the map frames as
    \"fit to frame.\"

9.  From the ****File**** pull-down menu, select ****Save****, and type
    the desired filename.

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
