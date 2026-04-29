## Advanced Tab (Output to Feature Classes) {#t131500 .heading2}

Select **Manage Data \> Outputs and Exports \> [Output to Feature
Classes](outputting_feature_data_to_warehouses.htm "Outputting Feature Data to Warehouses"){#h131493
.jumptemplate target="_self"}** to open the **Output to Feature
Classes** dialog box and to access this tab. This tab lets you edit the
**Target Feature Class** name, **Output Mode**, **Key Mode**, and
**AutoNumber Mode** values for the target feature class.

### Tab Options {#tab-options .heading3}

**Output settings**

This grid contains a listing of the features as they are selected in the
feature treeview on the
**[General](general_tab_(output_to_feature_classes).htm "General Tab (Output to Feature Classes)"){#h131497
.jumptemplate target="_self"}** tab of the **Output to Feature Classes**
dialog box. The rows are populated in the order of presentation on the
General tab.  This grid contains the following columns:

**Source**

This read-only column is populated with the folder path of the features
selected in the treeview on the **General** tab.

**Features to Output**

This read-only column is populated with the names of the features
selected in the treeview.

**Target Feature Class**

Select a target feature class name from the drop-down list, or type a
new name in the field.  You can also edit an existing feature class
name.  Only one set of source features may be output to a specific
target feature class in one run of the command \-- each target feature
class name must be unique.  The default name is the same name given for
the source features.  If you choose a new target feature class name, new
values are generated as needed for all subsequent columns in the grid.
 In the case of a query, any embedded spaces are replaced with an
underscore (\_).

**Output Mode**

Set one of the following output modes, based on the existence of the
target feature class in the target warehouse:  **New**, **Append**,
**Force Append**, **Append and Update**, and **Update**. These modes are
available from the list box that appears after you click in the field in
the column.

- **New** - New data.
- **Append** (the default) - Appends new records by doing a primary key
  comparison.  New key values are added, existing key values are
  skipped.
- **Force Append** - Appends all records and re-sequences primary key.
- **Append and Update** - Appends new records and updates existing
  records based on primary key value.
- **Update** - Only updates existing records by comparing primary key
  values.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **Output Mode**, **Key Mode**,
and **AutoNumber Mode** options may also be accessed by selecting the
button on the left side of a row (a right arrow appears in the button
indicating that the row has been selected) and then by clicking the
right mouse button, which opens a menu containing all the options.

**Key Mode**

Set one of the following key modes (only if the target feature class
does not exist in the target warehouse, that is, if the output mode is
**New**):  **New Key** or **Preserve Key**.  The default mode is
**Preserve Key** if the source has a displayable primary key; otherwise
the default is **New Key**.  These modes are available from the list box
that appears after you click in the field in the column.

- **New Key** - Create a new primary key column.  The **New Key** mode
  preserves the name(s), data type(s), and value(s) of any key field(s)
  as far as possible, but it does not retain them as the key in the new
  table; instead, an autonumber field is added to the new table and is
  identified as the key.  This autonumber key field name will be the
  "ID" string with a numeric suffix to generate a unique field name.
- **Preserve Key** - Use existing key column.  The **Preserve Key** mode
  preserves the name(s), data type(s), and value(s) of any key field(s)
  as far as possible and retains them as the key in the new table.

**AutoNumber Mode**

Set one of the following autonumber modes (only if the target feature
class does not exist in the target warehouse, that is, if the output
mode is **New**):

- **Preserve Definition** - Preserves the autonumber status of the field
  but not the data. Generates new data values for each record in the
  output table.
- **Preserve Values** - Preserves the existing data values in the field,
  but reverts the field definition to a simple gdbLong.
- **Preserve Definition and Values** (the default) - Preserves both the
  autonumber status of the field and the data values in the field.  This
  mode is only available if supported by the target data server.

These modes are available from the list box that appears after you click
in the field in the column.

**Target Coord System**

Displays the coordinate system name of the primary geometry field of the
selected target feature class.  This is a read-only field.  If the name
of the coordinate system is blank, a temporary name is supplied.  This
cell is blank if the selected target feature class is a nongraphic type
or if it has no coordinate system.  If the selected target feature class
is a new feature class, the default coordinate system of the target
connection is populated for a vector type; otherwise, for an image type,
the coordinate system of the source feature class is populated by
default.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can resize the size of the
columns on the grid, similar to spreadsheet columns.

**Select Source Attributes**

Select to open the **Output Attributes** dialog box that lets you select
a subset of fields.  You can use this option if only one record is
selected in the grid.

**Target Coordinate System**

Select to open the **[Target Coordinate
System](target_coordinate_system_dialog_box.htm "Target Coordinate System Dialog Box"){#h131501
.jumptemplate target="_self"}** dialog box, which lets you review and
set coordinate systems.  This option is enabled only when at least one
record is selected in the grid.

**Display target feature classes in map window**

Select to add a new legend entry to the active map window for each
selected feature class.  This box will be checked by default if the
active window is a map window.
