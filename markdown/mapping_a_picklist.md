##### Mapping a Picklist {#t342876 .heading5}

When you select from the ****Attribute Mapping**** dialog box an
attribute from the source feature class and one from the target feature
class and either of these feature classes has an associated picklist,
the ****Map Picklist**** button is enabled on this dialog box.  When you
click this button, the ****Map Picklist**** dialog box is displayed,
which lets you designate which values from the source and target
attributes are to be mapped together (by creating a *mapped pair*).  Or,
if only one feature class has an associated picklist, you can map a
constant to a picklist by typing the value into the dialog box directly.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \> \> Schema Remodeler** from **Start** menu.  The [Schema
    Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.
3.  Define a source connection to be used in the feature set.
4.  Define the target connection by selecting the ****Target**** tab, by
    selecting ****Output to database****, and by setting the target
    connection.
5.  Define a feature set by selecting the ****Feature Sets**** tab,
    specifying at least the feature set name, source connection, and the
    source and target feature classes for the feature set.
6.  Click in the ****Attribute Mapping**** cell for the feature set you
    are defining, and use the procedure below to map the picklist values
    of a source and a target attribute.

### Procedure {#procedure .heading3}

1.  In the [Attribute Mapping dialog
    box](attribute_mapping_dialog_box.htm "Attribute Mapping Dialog Box"){#h343031
    .jumptemplate target="_self"} that is displayed, create the mapping
    by selecting the appropriate source and target attributes (using the
    ****Source Field Name**** and ****Target Field Name**** columns,
    respectively, from the ****Map source fields to target fields****
    grid).

    ![](o343022.png){#f343022 .hgdalloutputslinkedgeomediatemplate
    height="325" width="350" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can also use
    the [expanded
    view](expanded_attribute_mapping_view.htm "Expanded Attribute Mapping View"){#h343030
    .jumptemplate target="_self"} to select the source and target
    attributes (fields) in a side-by-side layout, and then click
    ![](o343015.png){#f343015 .hgdalloutputslinkedgeomediatemplate
    height="23" width="30" vspace="0" hspace="0" align="bottom"
    border="0"} (****Add****) to add them to the ****Map source fields
    to target fields**** grid.

    ![](o343023.png){#f343023 .hgdalloutputslinkedgeomediatemplate
    height="325" width="350" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Select the mapping (row) in the ****Map source fields to target
    fields**** grid, and click ****Map Picklist****.

    ![](o343035.png){#f343035 .hgdalloutputslinkedgeomediatemplate
    height="372" width="400" vspace="0" hspace="0" align="bottom"
    border="0"}

    The ****Map Picklist**** *dialog box is displayed*.

    ![](o483209.png){#f483209 .hgdalloutputslinkedgeomediatemplate
    height="384" width="555" vspace="0" hspace="0" align="bottom"
    border="0"}

    \- OR -

    If only one of the attributes (either the source or the target) had
    an associated picklist, the ****Map Picklist**** dialog box could be
    displayed as shown below, and you would type in the missing values
    line-by-line in the ****Value**** field (in this case, the values
    for the ****Target attribute****).

    ![](o483270.png){#f483270 .hgdalloutputslinkedgeomediatemplate
    height="382" width="559" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The values that are
    mapped are the only ones stored, and any values you entered but did
    not map are not stored.  You cannot change a mapped value.  To
    accomplish this, you would need to remove the mapping, define a new
    value, and remap it.

3.  Select a value from the source attribute from the ****Source
    attribute**** grid, and the corresponding target attribute\'s value
    to which you want the source attribute to be mapped from the
    ****Target attribute**** grid.

4.  Click the ![](o343015.png){#f343015_1
    .hgdalloutputslinkedgeomediatemplate height="23" width="30"
    vspace="0" hspace="0" align="bottom" border="0"} (****Add****)
    button to add this mapped pair to the ****Mappings**** grid.

5.  Select the picklist source and target values for the remaining
    mapped pairs that you want to create.

    \- OR -

    Instead of performing this step and the two before it, click
    ****Find Exact**** to create mapped pairs from source and target
    attributes based on matching values only (descriptions do not have
    to match).

6.  Click ****Map Unmapped As Null**** to create picklist mappings for
    all the unmapped code values to a null. The target value for such
    mappings is shown as "\[Null Value\]".

7.  Click ****Remove Null Mappings**** to **** remove all the "\[Null
    Value\]" mappings from the mappings list.

8.  If you want to delete a mapped pair from the ****Mappings**** grid,
    select the pair to delete and then click the
    ![](o343024.png){#f343024 .hgdalloutputslinkedgeomediatemplate
    height="23" width="26" vspace="0" hspace="0" align="bottom"
    border="0"} (****Delete****) button.

9.  Click ****OK****.

10. Select ****File \> Save Transformation Warehouse**** to save the
    mapped picklist pairs that you have defined to the transformation
    warehouse.
