### Attributes Tab {#t121354 .heading3}

The **Attributes** tab appears on the **Feature Class Properties**
dialog box for all five database types. The attributes tab of the dialog
box is a grid with five columns: **Key**, **Field Name**, **DataType**,
**Displayable,** and **Description**. The data types can be changed only
for particular native field types in Oracle and SQL Server databases.

![AttributesTab](0121355.png){#f660501
.hgdalloutputslinkedgeomediatemplate height="392" width="511" vspace="0"
hspace="0" align="bottom" border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Key**

The **Key** column contains a check box with bitmaps for showing the
primary key field(s).  The bitmaps indicate the ordering of the fields
within the primary key.  This column is read-only for tables.  For
views, you have to select which fields comprise the primary key (this
needs to correspond to the primary key in the view\'s base table).  To
set a field as a primary key column, select the field or the entire row
in the grid, and then click **Select Primary Key for View**.  To remove
a field as a primary key column, select the field, and then click
**Unselect Primary Key for View**.  Use the space bar to toggle the
primary key.

**Field Name**

This field lists all the names of the attribute fields of the selected
feature class. It has a limit of 255 characters.

**DataType**

This field displays the data type of the attribute field. The data type
of a field is not editable for Access databases. For Oracle Object Model
databases, you can edit the data type of fields of particular types
using a drop-down combo box that lists all possible GDO data types for
the selected field. Only valid types are displayed. The list of valid
types is determined at run-time. For SQL Server and SQL Server Spatial,
you are allowed to change a field of type long, integer, or byte to
autonumber. You can do this through a drop-down list that is displayed
when you click in the cell of a field that is of data type long,
integer, or byte. The only valid values displayed are autonumber and the
type of field.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- In the Microsoft SQL Server databases, changing the data type of a
  field to autonumber will not automatically set the field to an
  identity type.  To ensure that an identity increment is set, you need
  to check the table by using SQL Server Enterprise Manager.
- In the Oracle Spatial Object Model database, setting the data type of
  a field to autonumber requires you to assign an existing sequence or
  to create and assign a sequence to the field.  The sequence will be
  used by the data server to automatically populate the autonumber
  field. Edits made outside of GeoMedia will not make use of the
  sequence unless a specific trigger is created.

You can also use short-cut keys to edit the field data type. Only valid
types for the field can be edited through short-cut keys. The short-cut
keys are as follows:

  -------------------- ------------------- ----------------
  **A** - AutoNumber   **G** - GUID        **M** - Memo
  **B** - Boolean      **H** - Character   **R** - Binary
  **C** - Currency     **I** - Integer     **S** - Single
  **D** - Double       **L** - Long        **T** - Byte
  **E** - Date\*                            
  -------------------- ------------------- ----------------

\*If the field's native data type is *datetime2/date/time*, **Database
Utilities** will automatically designate the *datetime2/date/time* field
as *Date* and set the format accordingly (\"Date/Time\" for datetime2,
\"Date\" for date, \"Time\" for time) if the client system has SQL
Server Native Client 10.0 (or higher) installed. If SQL Server Native
Client 10.0 (or higher) is not installed on the client system,
**Database Utilities** will designate the field as *Character* by
default; however, in this case, you still have the option to choose
*Date* as the data type from the **DataTyp**e drop-down list. If the
data type is designated as *Date*, you can choose the date format to be
applied to this attribute.

![Attribute Tab](o480608.png){#f480608
.hgdalloutputslinkedgeomediatemplate height="313" width="424" vspace="0"
hspace="0" align="bottom" border="0"}

If SQL Server Native Client 10.0 (or higher) is not installed on the
client system, and **Database Utilities** detects any of these character
field with defined size between 10 and 27 (which is specific to
datetime2/date/time field), it will display a warning message before the
Feature Class Properties dialog is displayed.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} SQLOLEDB ADO technology used
internally by **Database Utilities** does not recognize
*datetime2/date/time* attributes.

**Displayable**

This option determines whether the column will or will not be displayed
in GeoMedia. The default would be **Yes**, and it is editable through a
combo box that would appear when you click the field. You may also use
the short-cut keys to edit this property. The short-cut keys are as
follows:

**Y** - Yes

**N** - No

**Description**

Displays the description defined on that field. You can enter a new
description or edit the existing description that will be used only in
GeoMedia.

**Format**

Lists the various formats in which data of a particular data type will
be displayed in GeoMedia. When the data type of the selected field is
character or autonumber, it will not be shown.

**Precision**

Allows you to define the precision for your data when the data type of
the field is single or double.

When modifying an Oracle database, if an Autonumber data type is
selected for a field, the [Select
Sequence](select_sequence_dialog_box.htm "Select Sequence Dialog Box"){#h121356
.jumptemplate target="_self"} dialog box is displayed.

**Hypertext Check Box**

This check box is shown when the data type of the selected field is
character or memo.  Check this option if the field is to be shown as
hypertext in GeoMedia.

**Sequence Text Box**

This option is displayed when the data type of the selected field is
AutoNumber, and it displays the assigned sequence name.

**Change Sequence**

This option is displayed when the data type of the selected field is
AutoNumber. The [Select
Sequence](select_sequence_dialog_box.htm "Select Sequence Dialog Box"){#h121356_2
.jumptemplate target="_self"} dialog box is displayed when you select
**Change Sequence**.

**Assign/Update Picklist**

This option is only available with Edit Feature Class Metadata. It is
used to assign a picklist to the selected attribute. If the selected
field already has a picklist associated with it, the button caption
changes to \"Update Picklist\" and allows the associated picklist to be
updated. The Assign Picklist dialog is displayed when you select Assign
Picklist or Update Picklist.

**Select Primary Key for View**

To set a field as a primary key column, select the field or the entire
row in the grid, and then click **Select Primary Key for View**.

**Unselect Primary Key for View**

To remove a field as a primary key column, select the field, and click
**Unselect Primary Key for View**. You can use the space bar to toggle
the primary key. You can also use **K** as the short-cut key to toggle
the primary key.

+-------------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                                  |
|                                                                                           |
| [Overview of the Database Utilities](database_utilities.htm){target="_self"}              |
|                                                                                           |
| [Using Database Utilities with                                                            |
| Access](using_database_utilities_with_access.htm){target="_self"}                         |
|                                                                                           |
| [Using Database Utilities with the Oracle Object                                          |
| Model](using_database_utilities_with_the_oracle_spatial_object_model.htm){target="_self"} |
|                                                                                           |
| [Using Database Utilities with SQL Server (including SQL                                  |
| Azure)](using_database_utilities_with_sql_server_azure.htm){target="_self"}               |
|                                                                                           |
| [Using Database Utilities with SQL Server Spatial (including SQL                          |
| Azure)](using_database_utilities_with_sql_server_no_azure.htm){target="_self"}            |
|                                                                                           |
| [Using Database Utilities with PostGIS](750010.htm){target="_self"}                       |
|                                                                                           |
| [Using Database Utilities with GeoPackage](892869.htm){target="_self"}                    |
|                                                                                           |
| [Database Connection Dialog Box](database_connection_dialog_box.htm){target="_self"}      |
|                                                                                           |
| [Database Utilities Dialog Box](database_utilities_dialog_box.htm){target="_self"}        |
|                                                                                           |
| [Create GDOSYS Schema (Metadata Tables) Dialog                                            |
| Box](create_gdosys_schema_metadata_tables_dialog_box.htm){target="_self"}                 |
|                                                                                           |
| [Insert Feature Class Metadata Dialog                                                     |
| Box](insert_feature_class_metadata_dialog_box.htm){target="_self"}                        |
|                                                                                           |
| [Edit Feature Class Metadata](edit_feature_class_metadata.htm){target="_self"}            |
|                                                                                           |
| [Feature Class Properties Dialog                                                          |
| Box](feature_class_properties_dialog_box.htm){target="_self"}                             |
|                                                                                           |
| [General Tab](general_tab.htm){target="_self"}                                            |
|                                                                                           |
| [Geometry Tab](geometry_tab.htm){target="_self"}                                          |
|                                                                                           |
| [Select Sequence Dialog Box](select_sequence_dialog_box.htm){target="_self"}              |
|                                                                                           |
| [New Sequence Dialog Box](new_sequence_dialog_box.htm){target="_self"}                    |
|                                                                                           |
| [Delete Feature Class Metadata Dialog                                                     |
| Box](delete_feature_class_metadata_dialog_box.htm){target="_self"}                        |
|                                                                                           |
| [Assign Coordinate System Dialog                                                          |
| Box](assign_coordinate_system_dialog_box.htm){target="_self"}                             |
|                                                                                           |
| [Select Coordinate System Dialog                                                          |
| Box](select_coordinate_system_dialog_box.htm){target="_self"}                             |
|                                                                                           |
| [Rename Coordinate System Dialog                                                          |
| Box](edit_coordinate_system_dialog_box.htm){target="_self"}                               |
|                                                                                           |
| [Create Modification Log Triggers Dialog                                                  |
| Box](create_modification_log_triggers_dialog_box.htm){target="_self"}                     |
|                                                                                           |
| [Supporting Topics](121397.htm){target="_self"}                                           |
|                                                                                           |
| [About Hexagon](573725_2.htm){target="_self"}                                             |
+-------------------------------------------------------------------------------------------+
