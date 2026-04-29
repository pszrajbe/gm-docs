### Create New Layout Sheets that Follow a Linear Network {#t121267 .heading3}

The Batch Plotting utility provides the capability to specify a unique
map rotation of the base map for individual map sheets during
composition. This can be beneficial when processing map sheets that
follow a linear network, such as roads or rivers. This workflow assumes
that rotated rectangles have been digitized to depict the map extent
that follows a given linear network, and that all of the map sheets have
either a landscape or a portrait page orientation. Before running Batch
Plotting, some preliminary setup is required in the GeoWorkspace, which
includes:

1.  Inserting a label for the plot shape feature class or query.
2.  Determining the orientation of the plot shape labels.
3.  Aggregating the plot shape feature class (or query) with the
    orientation results produced during Step b, and outputting the
    appropriate map window rotation values using the **Functional
    Attributes** command. These output results provide the attribute
    value used for the map rotation in the Batch Plotting Utility.

### Workflow {#workflow .heading3}

1.  Create a Label query using the **Insert Label** command. Choose the
    feature class or query that denotes your plot shapes for **Label
    features in**. When specifying the orientation, select **Orient to
    geometry**. For all other settings, choose the appropriate
    parameters for your data.

    ![](o121268.png){#f121268 .hgdalloutputslinkedgeomediatemplate
    height="494" width="531" vspace="0" hspace="0" align="bottom"
    border="0"}

    The important property of this query is the orientation of the label
    placement. When the **Orient to geometry** option is selected, it
    orients the labels to the geometry of the longest segment of the
    plot shape. In addition, the labels are always placed upright,
    appearing right-reading regardless of the direction in which the
    plot shape was digitized. This becomes important when the
    orientation is calculated in the next step.

2.  Use the **Functional Attributes** command to calculate the
    orientation of the labels placed in Step #1. On the **Functional
    Attributes** dialog box, select the output query produced in Step #1
    to **Add functional attributes for**, and press the **New** button.
    On the **Functional Attribute** dialog box, define an appropriate
    attribute name, such as FA_Orientation. Select the **Geometry**
    category, and build the following expression:
    **ORIENTATION(Input.Offset)**.

    ![](o310229.png){#f310229 .hgdalloutputslinkedgeomediatemplate
    height="465" width="543" vspace="0" hspace="0" align="bottom"
    border="0"}

    The result of this command is to add a new attribute column
    containing the orientation of the labels. This value will be
    aggregated with their corresponding plot shapes in the next step.

3.  Use the **Aggregation** command to aggregate the orientation
    attribute calculated in Step #2 with the original plot shape feature
    class or query. The PlotShape feature class is defined as the
    **Summary** feature, and the Orientation of PlotShape query (from
    Step #2) is defined as the **Detail** feature. There are three types
    of aggregation available: Spatial, Attribute, or both. This will be
    an Attribute aggregation based on the Primary Key attribute of the
    Summary and Detail features. On the **Spatial Aggregation** tab, the
    **Aggregate where summary features** option is unchecked.

    ![](o310649.png){#f310649 .hgdalloutputslinkedgeomediatemplate
    height="402" width="596" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  On the **Attribute Aggregation** tab, select the Primary Key
    attributes for each. In this example, the Primary Key is ID1.

    ![](o310650.png){#f310650 .hgdalloutputslinkedgeomediatemplate
    height="402" width="596" vspace="0" hspace="0" align="bottom"
    border="0"}

    On the **Output** tab, you can build a function for landscape or
    portrait page orientations, or both. In this example, FA_Landscape
    calculates the map rotation angle for landscape page orientations,
    and FA_Portrait calculates the map rotation angle for portrait page
    orientations.

    -  FA_Landscape

    -FIRST(Detail.FA_Orientation)

    This function takes the calculated orientation and changes the
    orientation from positive to negative, or negative to positive. When
    performing map window rotations, positive values rotate
    counter-clockwise and negative values rotate clockwise. For example,
    when an orientation of the plot shape is calculated as -16.62
    degrees, the map window should be rotated 16.62 degrees. This
    function works for all landscape orientations because the label is
    placed right- reading and is oriented to the longest segment.

    -  FA_Portrait

    FIRST(IF(Detail.FA_Orientation\<0, -
    FIRST(Detail.FA_Orientation)-90,

    -FIRST(Detail.FA_Orientation)+90))

    This function also takes the calculated orientation and changes the
    orientation from positive to negative, or negative to positive.
    Portrait orientations also require an additional 90- degree rotation
    either clockwise or counter-clockwise. This function checks to see
    if the original orientation value is positive or negative, which
    determines the direction of rotation required, and then calculates
    the additional rotation. Negative orientations are rotated an
    additional 90 degrees clockwise (-90), and positive orientations are
    rotated an additional 90 degrees counter-clockwise (+90). The
    additional 90-degree rotation occurs after the original orientation
    values have been changed from positive to negative, or negative to
    positive.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} These are standard
    **If -- then** logical functions, which return multiple values. This
    command only allows a single output value, and is the reason for the
    initial FIRST function.

    ![](o310651.png){#f310651 .hgdalloutputslinkedgeomediatemplate
    height="402" width="596" vspace="0" hspace="0" align="bottom"
    border="0"}

    This concludes the preliminary setup for calculating page
    orientations that will be used in the Batch Plotting Utility.

5.  Start the Batch Plotting Utility and define the appropriate settings
    on the **General** tab. On the **Base Map** tab, instead of using
    the original PlotShape feature class for the **Extent of map defined
    by**, use the Aggregation query produced in Step #3. When selecting
    the Angle for the Map rotation, select the appropriate page
    orientation attribute from the pull-down list; either FA_Landscape
    or FA_Portrait.

+--------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                             |
|                                                                                      |
| [Overview of the Batch Plotting                                                      |
| Utility](overview_of_batch_plotting.htm){target="_self"}                             |
|                                                                                      |
| [Technical Summary](technical_summary.htm){target="_self"}                           |
|                                                                                      |
| [Attribute SmartFrame Groups in Layout                                               |
| Templates](attributing_smartframe_groups_in_layout_templates.htm){target="_self"}    |
|                                                                                      |
| [Create a New Select Batch Plotting                                                  |
| File](create_a_new_select_batch_plotting_file.htm){target="_self"}                   |
|                                                                                      |
| [Create a New Compose Batch Plotting                                                 |
| File](create_a_new_compose_batch_plotting_file.htm){target="_self"}                  |
|                                                                                      |
| [Load an Existing Batch Plotting                                                     |
| File](load_an_existing_batch_plotting_file.htm){target="_self"}                      |
|                                                                                      |
| [Modify an Existing Batch Plotting                                                   |
| File](modify_an_existing_batch_plotting_file.htm){target="_self"}                    |
|                                                                                      |
| [Export Batch Plotting Files to Disk                                                 |
| Files](export_batch_plotting_files_to_disk_files.htm){target="_self"}                |
|                                                                                      |
| [Print a Batch Plotting File](print_a_batch_plotting_file.htm){target="_self"}       |
|                                                                                      |
| [Command Line User Interface](command_line_user_interface.htm){target="_self"}       |
|                                                                                      |
| [Variable Text String                                                                |
| Substitution](variable_text_string_substitution.htm){target="_self"}                 |
|                                                                                      |
| [GeoMedia Batch Plotting (.gbp) File Format - XML                                    |
| Schema](geomedia_batch_plotting_(.gbp)_file_format_-_xml_schema.htm){target="_self"} |
|                                                                                      |
| [Sheet Selection Dialog Box](sheet_selection_dialog_box.htm){target="_self"}         |
|                                                                                      |
| [Sheet Composition Dialog Box](sheet_composition_dialog_box.htm){target="_self"}     |
|                                                                                      |
| [Sheet Composition Dialog Box - General                                              |
| Tab](sheet_composition_dialog_box_-_general_tab.htm){target="_self"}                 |
|                                                                                      |
| [Sheet Composition Dialog - Base Map                                                 |
| Tab](sheet_composition_dialog_box_-_base_map_tab.htm){target="_self"}                |
|                                                                                      |
| [Sheet Composition Dialog Box - Overview Map                                         |
| Tab](sheet_composition_dialog_box_-_overview_map_tab.htm){target="_self"}            |
|                                                                                      |
| [Sheet Composition Dialog Box - Locator Index Map                                    |
| Tab](sheet_composition_dialog_box_-_locator_index_map_tab.htm){target="_self"}       |
|                                                                                      |
| [Sheet Composition Dialog Box - Adjoining Index Map                                  |
| Tab](sheet_composition_dialog_box_-_adjoining_index_map_tab.htm){target="_self"}     |
|                                                                                      |
| [Group Properties Dialog Box](group_properties_dialog_box.htm){target="_self"}       |
|                                                                                      |
| [Print Dialog Box](print_dialog_box.htm){target="_self"}                             |
|                                                                                      |
| [Settings Dialog Box](settings_dialog_box_batchplotting.htm){target="_self"}         |
|                                                                                      |
| [Export Options Dialog                                                               |
| Box](export_options_dialog_box_batchplotting.htm){target="_self"}                    |
|                                                                                      |
| [Export Browse for Folder Dialog                                                     |
| Box](export_browse_for_folder_dialog_box.htm){target="_self"}                        |
|                                                                                      |
| [Supporting Topics](121275.htm){target="_self"}                                      |
|                                                                                      |
| [About Hexagon](573725.htm){target="_self"}                                          |
|                                                                                      |
| [Product Documentation Copyright and Terms of Use](759985.htm){target="_self"}       |
+--------------------------------------------------------------------------------------+
