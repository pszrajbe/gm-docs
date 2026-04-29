##### Defining a Feature Set (Export to File) {#t342879 .heading5}

This tab lets you define a *feature set*, which specifies the data that
is pulled from the input data source, how it is filtered and
transformed, and how it is mapped to the output.  You must define at
least one feature set before you can execute Schema Remodeler. Whether
outputting to a read-write GDO warehouse or exporting to a file,
defining a feature set involves specifying a unique name, an input
feature class, optional transformations, and whether or not the feature
set is currently active.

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
    selecting **Export to files**, and by setting the target connection.

### Procedure {#procedure .heading3}

1.  Select the **Feature Sets** tab of the **Schema Remodeler** dialog
    box.

    ![](o487867.png){#f487867 .hgdalloutputslinkedgeomediatemplate
    height="326" width="495" vspace="0" hspace="0" align="bottom"
    border="0"}

    This tab displays the **Target export to files grid since you
    selected Export to file** *on the* **Target** *tab*.

2.  Edit the default name that appears under the **Feature Set Name**
    column if you want.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Feature sets are
    displayed and executed in the order in which they are defined, and
    they cannot be reordered.

3.  Select the source connection and source feature class by selecting
    them from their respective columns in the **Target export to files**
    grid.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}

    - A new row in the grid is added immediately after you select the
      **Source Feature Class** for the current row.  In this way, you
      can add new feature sets.
    - To delete a feature set, select the row for the feature set, and
      click **Delete**.  You can also use the DELETE key.

4.  Check the check box at the beginning of the row to specify that the
    feature set is active (only active feature sets are processed when
    Schema Remodeler is executed).

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}

    - To make all of the feature sets active, click **Select All**.
    - To make all of the feature sets not active, click **Unselect
      All**.

5.  Check the **Map all unmapped picklist values as null** check box and
    click **Execute** to export NULLs for all picklist values that are
    not mapped.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} This is a global
    setting and will apply to all picklist values across all feature
    sets.

6.  Click the **Transformations** cell for the feature set, and then
    select one or more transformations if you want the source data to be
    transformed before being output to the target feature class.

    *If you select one or more transformations, the word \'Transformed\'
    is displayed in the* **Transformations** *cell for the feature set*.

7.  Click the **Export Parameters** cell for the feature set, and then
    select the export parameters for the export format that you had
    selected in the **Target** tab.

    *When you define the export parameters, the word \'Set\' is
    displayed in the* **Export Parameters** *cell for the feature set*.

8.  Click the **Attribute Mapping** cell for the feature set, and then
    select the attributes that you want to map from the **Define Output
    Fields** dialog box that is displayed.

    *If you correctly map one or more attributes, the word \'Mapped\' is
    displayed in the* **Attribute Mapping** *cell for the feature set*.

9.  Click the **Tileset** cell for the feature set, and select a tileset
    from the drop-down list that is displayed.  The list contains all of
    the tilesets that were defined using the **Tilesets** tab.

10. [Save the
    changes](saving_changes_to_the_transformation_warehouse.htm "Saving Changes to the Transformation Warehouse"){#h343006
    .jumptemplate target="_self"} to the transformation warehouse.
