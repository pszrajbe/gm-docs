##### Mapping Attributes (Output to Database) {#t342875 .heading5}

This procedure lets you define and view the attribute (field) mappings
in column format or in an expanded, side-by-side view.  The [expanded
attribute mapping
view](expanded_attribute_mapping_view.htm "Expanded Attribute Mapping View"){#h343030
.jumptemplate target="_self"} includes additional options that help you
to visualize the mappings.  You can switch to and from the expanded view
using the ![](o343011.png){#f343011 .hgdalloutputslinkedgeomediatemplate
height="22" width="23" vspace="0" hspace="0" align="bottom" border="0"}
and ![](o343012.png){#f343012 .hgdalloutputslinkedgeomediatemplate
height="20" width="21" vspace="0" hspace="0" align="bottom" border="0"}
buttons, respectively.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \>** **\> Schema Remodeler** from **Start** menu.  The [Schema
    Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.
3.  Define a source connection to be used in the feature set.
4.  Define the target connection by selecting the **Target** tab, by
    selecting **Output to database**, and by setting the target
    connection.
5.  Define a feature set by selecting the **Feature Sets** tab,
    specifying at least the feature set name, source connection, and the
    source and target feature classes for the feature set.  Use the
    procedure below to map the attributes for the feature set.

### Procedure {#procedure .heading3}

1.  Click in the **Attribute Mapping** cell for the feature set you are
    defining, and then click the cell button to display the [Attribute
    Mapping dialog
    box](attribute_mapping_dialog_box.htm "Attribute Mapping Dialog Box"){#h343031
    .jumptemplate target="_self"}.

    ![](o343022.png){#f343022 .hgdalloutputslinkedgeomediatemplate
    height="325" width="350" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Attribute names
    cannot be changed on this dialog box.  To add, remove, or rename
    attributes, you first need to [create a new target feature
    class](creating_a_new_target_feature_class.htm "Creating a New Target Feature Class (Output to Database)"){#h343021
    .jumptemplate target="_self"}.

    On the **Attribute Mapping** dialog box, you can view the source and
    target feature classes in a side-by-side view by clicking
    ![](o343011.png){#f343011_1 .hgdalloutputslinkedgeomediatemplate
    height="22" width="23" vspace="0" hspace="0" align="bottom"
    border="0"} (**Expand**).

2.  Click ![](o343011.png){#f343011_2
    .hgdalloutputslinkedgeomediatemplate height="22" width="23"
    vspace="0" hspace="0" align="bottom" border="0"} (**Expand**).

    ![](o343023.png){#f343023 .hgdalloutputslinkedgeomediatemplate
    height="325" width="350" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  To map individual attributes from the source and target feature
    classes, select an attribute from the **Source feature class**
    field, the attribute to which you want to map the selected attribute
    from the **Target feature class** field, and click the
     ![](o343015.png){#f343015 .hgdalloutputslinkedgeomediatemplate
    height="23" width="30" vspace="0" hspace="0" align="bottom"
    border="0"}(**Add**) button.

    *The attribute mapping is added to the* **Map source fields to
    target fields** *grid*.

4.  To remove an attribute mapping from the **Map source fields to
    target fields** grid, select the appropriate row, and then click the
    ![](o343024.png){#f343024 .hgdalloutputslinkedgeomediatemplate
    height="23" width="26" vspace="0" hspace="0" align="bottom"
    border="0"} (**Delete**) button.

5.  If you want to map a target attribute to a constant, select the
    entry named **Constant** from the **Source feature class**.

    ![exclamation_point_icon](769380.png){#f769380
    .embeddedgiffiletemplate height="32" width="32" vspace="0"
    hspace="0" align="bottom" border="0"} Make sure you are selecting
    the **Constant** entry that appears in *italics* (this option is
    available from the expanded view only) rather than another attribute
    that may be named Constant.

    *The* [Constant dialog
    box](constant_dialog_box.htm "Constant Dialog Box"){#h343032
    .jumptemplate target="_self"} is displayed.

    ![](o343025.png){#f343025 .hgdalloutputslinkedgeomediatemplate
    height="145" width="246" vspace="0" hspace="0" align="bottom"
    border="0"}

6.  Specify a value for the constant, and then click **OK**.

7.  Select an attribute from the **Target feature class**, and click the
    ![](o343015.png){#f343015_1 .hgdalloutputslinkedgeomediatemplate
    height="23" width="30" vspace="0" hspace="0" align="bottom"
    border="0"}(**Add**) button.

    *The mapping is added to the* **Map source fields to target fields
    grid, with Constant(\<value\>)** *shown in the* **Source Field
    Name** *column*.

8.  If you want to map a target attribute to a sequence, select the
    entry named Sequence from the **Source feature class**.

    ![exclamation_point_icon](769380.png){#f769380_1
    .embeddedgiffiletemplate height="32" width="32" vspace="0"
    hspace="0" align="bottom" border="0"} Make sure you are selecting
    the Sequence entry that appears in *italics* (this option is
    available from the expanded view only) rather than another attribute
    that may be named Sequence.

    *The* [Sequence dialog
    box](sequence_dialog_box.htm "Sequence Dialog Box"){#h343033
    .jumptemplate target="_self"} is displayed.

    ![](o343026.png){#f343026 .hgdalloutputslinkedgeomediatemplate
    height="145" width="246" vspace="0" hspace="0" align="bottom"
    border="0"}

9.  Select a start value and an increment for the sequence, and click
    **OK**.

10. Select an attribute from the **Target feature class**, and click the
    ![](o343015.png){#f343015_2 .hgdalloutputslinkedgeomediatemplate
    height="23" width="30" vspace="0" hspace="0" align="bottom"
    border="0"}(**Add**) button.

    *The mapping is added to the* **Map source fields to target fields
    grid, with Sequence(\<start value\>:\<increment value\>)** *shown in
    the* **Source Field Name** *column*.

11. Click **Find Exact** if you want Schema Remodeler to automatically
    match source fields with target fields, based on the field names and
    types.

12. The **Map Picklist** button is enabled when the selected source or
    target field has an associated picklist.  Click **Map Picklist** to
    display the [Map Picklist dialog
    box](map_picklist_dialog_box.htm "Map Picklist Dialog Box"){#h343034
    .jumptemplate target="_self"} that lets you map the picklist.

13. Check the **Global** check box to designate an attribute mapping as
    a global mapping.  If checked, the attribute mapping definition,
    including any picklist mapping, is saved as a global mapping.  Any
    time a feature is selected for mapping, the global attribute
    mappings are checked first for any matches.  If any are found, that
    mapping is automatically displayed in the **Attribute Mapping**
    dialog box, and you can accept it or modify it before finalizing the
    mappings for that feature.

14. Uncheck the **Global** check box to remove the Global setting for
    mappings of the selected source and target pair from all feature
    sets. Unchecking will display the following dialog box.

    ![](915520.png){#f915520 height="148" width="362" vspace="0"
    hspace="0" align="bottom" border="0"}

    Clicking **Yes** will remove the Global setting for mappings of the
    selected source and target pair from all feature sets.

    Clicking **No** will remove the currently selected source and target
    pair from the global mapping. This will allow you to override an
    attribute mapping's global setting, to define a different source
    field for the selected target field, and to exclude it from any
    further global setting updates. When a new feature set is defined,
    the global setting will continue to be honored.

    Clicking **Cancel** will cancel the change.

15. Click ![](o343012.png){#f343012_1
    .hgdalloutputslinkedgeomediatemplate height="20" width="21"
    vspace="0" hspace="0" align="bottom" border="0"} (**Collapse**) to
    return to the standard **Attribute Mapping** view if you want.

16. Click **OK** on the **Attribute Mapping** dialog box.

17. Select **File \> Save Transformation Warehouse** to save the
    attribute mappings that you have defined to the transformation
    warehouse.
