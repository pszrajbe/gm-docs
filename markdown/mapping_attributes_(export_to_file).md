##### Mapping Attributes (Export to File) {#t342882 .heading5}

This procedure lets you define and view the attribute (field) mappings
for the output files for which the data is to be exported.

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
4.  Define the target connection by selecting the **Target** tab, by
    selecting **Export to file**, and by setting the export format,
    coordinate system file, and export folder.
5.  Define a feature set by selecting the **Feature Sets** tab,
    specifying at least the feature set name, source connection, source
    feature class, and export parameters for the feature set.  Use the
    procedure below to define the output fields for the feature set.

### Procedure {#procedure .heading3}

1.  Click in the **Attribute Mapping** cell for the feature set you are
    defining, and then click the cell button to display the [Define
    Output Fields dialog
    box](define_output_fields_dialog_box.htm "Define Output Fields Dialog Box"){#h343057
    .jumptemplate target="_self"}.

    ![](o343053.png){#f343053 .hgdalloutputslinkedgeomediatemplate
    height="310" width="350" vspace="0" hspace="0" align="bottom"
    border="0"}

    This dialog box displays a grid that consists of three columns.

2.  Check the **Select** check box if you want to include this field in
    the output format.

    *The* **Output Field Name** *column is ignored for fields that are
    not selected*.

3.  Note that the **Input Field Name** column displays all of the fields
    (including those created by transformations) that are available for
    export, and is read-only.

4.  Note that the **Output Field Name** column displays the output field
    name. You can specify a different name for this field if you want.

5.  Click **Select All** if you want to select all of the fields for
    output.

6.  Click **Unselect All** if you want all fields to be \"unselected\"
    (not selected for output).

7.  Click **OK**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Those export
    formats that do not export attributes (such as MicroStation 7) will
    ignore all field mappings except for the geometry column.

8.  Save the changes to the transformation warehouse.
