##### Create Table Dialog Box {#t342893 .heading5}

This dialog box is displayed when the \<Create Like?\> option is
selected from the **Target Feature Class** drop-down list on the
**Feature Sets** tab of the [Schema Remodeler dialog
box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
.jumptemplate target="_self"}.

This dialog box lets you create a new table in the target warehouse.
 You can do this by entering the fields of the table manually, or by
using an existing table as a template.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When you create a table, it is
created immediately (not upon executing Schema Remodeler).

### Dialog Box Options {#dialog-box-options .heading3}

**Table name**

Lets you specify a unique name for the table to be created.

**Filter**

Lets you enter a filter that narrows the list for tables in the **Create
like** drop-down list (see the option immediately below) to only those
tables whose names contain the text that you specify in this field.

**Create like**

This drop-down list displays a list of tables in both the source and
target connections from which you can select a table to be the template
for the new target table to be created.  The contents of this list can
be limited if a filter has been defined (see the option immediately
above).  Selecting a table from this list populates the **Field
definitions** grid (see the option immediately below) with that table?s
definition.

**Field definitions**

This grid lets you define the fields in the new target table.

**Key**

Optional.  If checked, indicates that the field is a primary field.
 Only single primary keys are supported.  Autonumber is not supported
for Oracle.

**Field Name**

A unique name (required).

**Field Type**

The field type (required).  If the field type is a geometry type
(SpatialPoint, SpatialLine, SpatialArea, SpatialAny, Coverage (Raster),
or GraphicsText), a coordinate system must also be defined.

**Size**

The size of the field (for fields other than geometry fields).

**Coordinate System**

Must be defined if the field type is a geometry type (SpatialPoint,
SpatialLine, SpatialArea, SpatialAny, RasterCoverage, or GraphicsText).
 You can select from a list of existing coordinate system GUIDs from the
target warehouse. The Coordinate System defaults to the coordinate
system of the selected table if it exists in the target connection. If
not, the Coordinate System defaults to the default coordinate system of
the target connection if it is defined.  If not, the first coordinate
system in the list is the default.

You can add new fields by entering a new field name on the blank row at
the bottom of the grid. You can rename a field by selecting the **Field
Name** cell in the grid and by typing a new name. You can alter the
field type of an existing field by selecting a new type in the drop-down
list under the **Field Type** column. You can also delete a field by
clicking on the field?s **Field Name** cell and by pressing DELETE or by
selecting Delete from the popup menu after a right button click.
Multiple fields may be selected for deletion at one time.  A
confirmation is required before the delete.

**OK**

Creates the specified table in the target warehouse.

**Cancel**

Dismisses the dialog box without creating the specified table.
