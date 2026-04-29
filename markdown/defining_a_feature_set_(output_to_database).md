##### Defining a Feature Set (Output to Database) {#t342874 .heading5}

This tab lets you define a *feature set*, which specifies the data that
is pulled from the input data source, how it is filtered and
transformed, and how it is mapped to the output.  You must define at
least one feature set before you can execute Schema Remodeler. Whether
outputting to a read-write GDO warehouse or exporting to a file,
defining a feature set involves specifying a unique name, an input
feature class, optional transformations, and whether or not the feature
set is currently active.

This procedure lets you define the feature set in column format or in an
expanded, side-by-side view.  The [expanded feature set
view](expanded_feature_set_view.htm "Expanded Feature Set View"){#h343020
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
    2023 \> \> Schema Remodeler** from **Start** menu.  The [Schema
    Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.
3.  Define a source connection to be used in the feature set.
4.  Define the target connection by selecting the **Target tab,** by
    selecting **Output to database**, and by setting the target
    connection.

### Procedure {#procedure .heading3}

1.  Select the **Feature Sets** tab of the **Schema Remodeler** dialog
    box.

    ![](o487865.png){#f487865 .hgdalloutputslinkedgeomediatemplate
    height="360" width="548" vspace="0" hspace="0" align="bottom"
    border="0"}

    This tab displays the **Target output to database grid since you
    selected Output to database** *on the* **Target** *tab*.

2.  Click the ![](o343011.png){#f343011_1
    .hgdalloutputslinkedgeomediatemplate height="22" width="23"
    vspace="0" hspace="0" align="bottom" border="0"} **Expand** button
    if you want to map the source and target features using an expanded,
    side-by-side layout.

    ![O487866.png](882927.png){#f882927 .embeddedpngfiletemplate
    height="351" width="533" vspace="0" hspace="0" align="bottom"
    border="0"}\
    \

3.  If you are working in the expanded (side-by-side) view, select the
    **Source Feature Class** from the left side, the **Target Feature
    Class** to which it is to be mapped from the right side, and click
    the ![](o343015.png){#f343015 .hgdalloutputslinkedgeomediatemplate
    height="23" width="30" vspace="0" hspace="0" align="bottom"
    border="0"} (**Down Arrow**) button to create the feature set in the
    **Target output to database** grid.

    *The feature set is added to the* **Target output to database**
    *grid, using the source and target feature classes that you
    specified*.

    \- OR -

    If you are working in the standard view, select the source
    connection, source feature class, and target feature class by
    selecting them from their respective columns in the **Target output
    to database** grid.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}

    - A new row in the grid is added immediately after you select the
      **Source Feature Class** for the current row.  In this way, you
      can add new feature sets.
    - To delete a feature set, select the row for the feature set, and
      click **Delete**.  You can also use the DELETE key.

4.  Edit the default name that appears under the **Feature Set Name**
    column.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Feature sets are
    displayed and executed in the order in which they are defined, and
    they cannot be reordered.

5.  Check the check box at the beginning of the row to specify that the
    feature set is active (only active feature sets are processed when
    Schema Remodeler is executed).

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}

    - To make all of the feature sets active, click **Select All**.
    - To make all of the feature sets not active, click **Unselect
      All**.

6.  Check the **Map all unmapped picklist values as null** check box and
    click **Execute** to export NULLs for all picklist values that are
    not mapped.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} This is a global
    setting and will apply to all picklist values across all feature
    sets.

7.  Click the **Transformations** cell for the feature set, and then
    select one or more transformations if you want the source data to be
    transformed before being output to the target feature class.

    *If you select one or more transformations, the word \'Transformed\'
    is displayed in the* **Transformations** *cell for the feature set*.

8.  Click the **Attribute Mapping** cell for the feature set, and then
    select the attributes that you want to map.

    *If you correctly map one or more attributes, the word \'Mapped\' is
    displayed in the* **Attribute Mapping** *cell for the feature set*.

9.  To [create a new target feature
    class](creating_a_new_target_feature_class.htm "Creating a New Target Feature Class (Output to Database)"){#h343021
    .jumptemplate target="_self"} that is based on an existing feature
    class, click the cell in the **Target Feature Class** column and
    select \<Create Like\...\> from the drop-down list that is
    displayed.

10. Click ![](o343012.png){#f343012_1
    .hgdalloutputslinkedgeomediatemplate height="20" width="21"
    vspace="0" hspace="0" align="bottom" border="0"} (**Collapse**) to
    return to the standard feature set view if you want.

11. [Save the
    changes](saving_changes_to_the_transformation_warehouse.htm "Saving Changes to the Transformation Warehouse"){#h343006
    .jumptemplate target="_self"} to the transformation warehouse.
