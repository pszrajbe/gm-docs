### Sheet Composition Dialog - Base Map Tab {#t121232 .heading3}

The caption of the **Base Map** tab matches its attribute value listed
in the **Map frames** table. If there is only a single map frame in the
Layout template, and it has not been attributed, the caption will be
**Base Map**. The **Base Map** tab provides the available options for
defining the parameters for the composition of the Base map.

The Base map designation is different from the other map types
(overview, index, and so forth) because a separate layout sheet is
produced for each record found in the plot shape definition and is
identified by the feature class or query specified in the **Extent of
map defined by** option. All other map types essentially produce a
single, variable image based on their corresponding plot shape
definition, and they are placed on each Base map composition.

![](o310655.png){#f310655 .hgdalloutputslinkedgeomediatemplate
height="744" width="573" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Options {#dialog-options .heading3}

**Base Map**

**What is a base map?**

Open a Help topic explaining the concept of a Base map, which is the
primary map that you select to be plotted in detail. It is the main
focus of your plot and is typically the largest map frame on the layout
sheet. Overview and Index maps illustrate the relationship of the Base
map to a larger or adjoining geographical area, and they are generally
shown as overview images in small frames with less detail. The
illustration to the right of the [What is a base
map?](what_is_a_base_map_.htm "What is a base map?"){#h121193
.jumptemplate target="_self"} option provides an example preview of a
typical Base map.

**Extent of map defined by**

Select a feature class or query from the list that defines the
geographic extent of your Base map. This is also referred to as a plot
shape definition. The number of records found in the selected feature
class or query will determine the number of layout sheets that will be
generated.

Feature classes and queries (Queries query folder) listed will only
include those that originated from an area or compound geometry type.
The area defined for each record determines the geographic extent of the
map graphics that are placed within the map frame in each of the layout
sheets.

When the map extent has been defined, the **Filter** option is enabled.
In addition, all attribute names associated with the map extent record
are listed in the **Select** **attribute to be used for file name** **or
sheet name** option. If an attribute has alias name defined, this list
contains the alias name in place of attribute name.

**Filter**

Open the **Filter** dialog. The caption on the dialog will read **\<map
extent feature class or query name\> Filter**. Queries produced on the
**Filter** dialog will be temporary, for the sole purpose of Batch
Plotting. They will not be saved in the GeoWorkspace.

**Map extent defines a geographic quadrangle**

When checked, the base map frame is filled using the Geographic Frame
method for the map extent instead of Existing Shape, calculating the
upper-left and lower-right corners of each quadrangle from the plot
shape record. The default value is unchecked.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This option is designed
specifically for quadrangle defined plot shapes, that is, four- sided
plot shapes that define two constant lines of longitude and two constant
lines of latitude. If multi-sided polygons are encountered that do not
fit this definition, such as the outline of the state of Alabama, a
quadrangle definition is calculated based on the minimum and maximum
lines of longitude and latitude.

**When the extent is defined by a geometry collection**

Specify how the graphic extent of the Base Map is defined when geometry
collections are encountered within the plot shape record. The default
setting is the **Use largest geometry in collection** option. This
option is enabled only when the **Map extent defines a geographic
quadrangle** option is unchecked.

**Use largest geometry in collection**

Uses the largest polygon in the collection to generate the map extent.
All other polygons in the collection are omitted.

**Use all geometries in collection**

All of the polygons within the geometry collection are included within
the map extent.

**Select attribute to be used for file name or sheet name**

Select an attribute or attribute alias name from the list to identify
what attribute value will be used for the composed sheet name. During
the Batch Plotting composition process, a new sheet is temporarily
created in the layout window. Sheet names and output filenames must be
unique. Therefore, if Batch Plotting detects duplicate sheet names, it
will append a number to the sheet name - for example 'New Folder', 'New
Folder (2)', 'New Folder (3)'. When sheet names are generated, special
characters (\\, /, : ,\* ,\" ,\< ,\> ,\|) are replaced with an
underscore (\_ ), potentially impacting output filenames.

**Content of map defined by (named legend)**

Select a **Named legend** definition from the list of available named
legends. The **Named legend** is responsible for determining map content
(through warehouse connections) and the symbology for each of the map\'s
features placed in the layout sheet.

**Plot scale**

Specify **User defined** or **Fit to frame** **\[scaled
automatically\]** as the plot scale. **User defined** is the default
setting when the selected layout frame group is designated as the **Base
map**, and it is based on the GeoWorkspace Nominal Map Scale setting.

**User defined**

When selected, the map is placed in the map frame at the specified plot
scale, placing the center of the geographic extent relative to the
center of the map frame. If the size of the scaled plot shape does not
match the size of the map frame, the map frame will be resized to
accommodate the user-defined plot scale. This selection may cause the
map rendering to extend off of the layout sheet. This only occurs with
the user-defined scaling option. To avoid this, you should construct the
map frames relative to the plot shape feature classes (with the intended
plot scale in mind). For example, if the scale of the Base map is 1 inch
to the mile (1:63,360) and the Base map frame is 10 inches by 14 inches,
the Base map plot shape features should be 10 miles by 14 miles, so when
they are scaled to 1:63,360 and placed in the map frame, they are an
exact fit. If the plot shapes are irregular and different sizes and you
want the Base map on all of the layout sheets to be the same scale, the
user-defined scale should be determined such that the largest plot shape
occurrence will never exceed the size of the Base map frame when placed
at the specified scale.

**Fit to frame \[scaled automatically\]**

The scale for each map processed will be calculated individually,
performing a "best fit" of the map definition relative to the map frame
in the 'X' or 'Y' direction. After the scale has been calculated, the
center of the map\'s geographic extent will be placed relative to the
center of the map frame. When this option is selected, **User defined**
option is disabled.

**Map Rotation**

Specify the angle (degree) to define the map rotation during processing
and to set the degree value from a list. During processing, the
temporary map window created for the construction of the base map will
be rotated to the appropriate amount before transferring the graphics
into the layout frame.

**Angle \[deg\]**

When selected, the same map rotation is applied to all base maps being
processed. The **Angle \[deg\]** list is disabled until you specify a
map extent feature class or query on the Base Map tab. The default value
is 0.00 degrees. Values entered must be numeric. Any values entered that
are not between -360.00 and 360.00 are converted to fall within that
range. If the value of the selected attribute is NULL for any of the
selected plot shape records, the rotation angle is considered as 0.

The list has an alphabetized list of all numeric attributes associated
with the selected plot shape. If an attribute has alias name defined,
this list contains the alias name in place of attribute name. The list
also has an entry **Expression**. Select **Expression** to open the
[Functional
Attributes](functional_attributes_dialog_box.htm "Functional Attributes Dialog Box"){#h131010
.jumptemplate target="_self"} dialog. You can build any numeric
expression to specify the map rotation. You can also enter an expression
that uses alias names instead of original names, but the alias names
must be enclosed within the alias delimiters. For example, if the
original attribute name is "STATE_NAME" and the alias name is "State
Name", the expression "STATE_NAME = 'Alabama'" must be entered as
"{#State Name#} = 'Alabama'".

Attributes with the following data types are available in the **Angle
\[deg\]** list:

- Integer
- Long
- Single
- Double

**Place cartographic grid**

Check this option to generate a [![](arrowright.gif){#i121234
.expandicon
border="0"}cartographic](javascript:toggleBlock('121234') "Cartographic Grid"){#h121234
.expandingblocktemplate target="_self"} grid based on parameters that
have been saved to a grid definition file.

::: {#d121234 .expandingblock style="display:none"}
A cartographic grid is a combination of a neatline, grid, and/or ticks
and crosses. Each of these items can be defined in terms of geographic
(Latitude and Longitude) or projection (Easting and Northing)
coordinates, which are used to reference the location of features on a
map.
:::

**Grid definition**

Browse to select a grid definition file to define the cartographic grid
to be placed on each of the Base maps. This XML file contains all of the
parameters necessary for placing a [![](arrowright.gif){#i121236
.expandicon
border="0"}neatline](javascript:toggleBlock('121236') "Neatline"){#h121236
.expandingblocktemplate target="_self"}, grid lines, ticks and crosses,
and their associated labels. The geographic extent for the neatline
definition will be based on each plot shape processed.

::: {#d121236 .expandingblock style="display:none"}
A neatline is the outline surrounding the map content.  It is generally
defined in terms of geographic or projected coordinates, and typically
defines the extent of the map\'s grid lines and its ticks and crosses.
:::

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
