##### Define Output Fields Dialog Box {#t342894 .heading5}

Use this dialog box to select which fields are to be exported to the
file format that you selected.  This dialog box displays when you click
the cell button from the **Attribute Mapping** column on the **Feature
Sets** tab of the [Schema Remodeler dialog
box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
.jumptemplate target="_self"} when your target output type (that you
specified on the **Target** tab of the **Schema Remodeler** dialog box)
is **Export to file**.

### Dialog Box Options {#dialog-box-options .heading3}

This dialog box displays a three-column grid.

**Select**

This check box specifies whether or not to include this field in the
output format. Check this box if you want to include this field in the
output format.

**Input Field Name**

Displays all of the fields (including those created by transformations)
that are available for export, and is read-only.

**Output Field Name**

Displays the output field name. You can specify a different name for
this field if you want.

**Select All**

Lets you select all of the fields for output.

**Unselect All**

Lets you unselect all fields for output so that all fields are not
selected.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **Output Field Name** column
is ignored for fields that are not selected. Also, those export formats
that do not export attributes (such as MicroStation DGN) will ignore all
field mappings except for the geometry column.

**OK**

Saves the field mappings and dismisses the dialog box.

**Cancel**

Dismisses the dialog box without saving the mappings.
