### Select Coordinate System Dialog Box {#t121366 .heading3}

Click **Select Coordinate System** on the **Assign Coordinate System**
dialog to display this dialog box, which allows you to review existing
coordinate systems, create new coordinate systems, delete existing
coordinate systems, rename the names and descriptions of coordinate
systems, and assign them to the feature class geometry selected on the
previous dialog. It also allows you to create a new coordinate system.

This dialog is also displayed when you select the **Assign Coordinate
System** option on the **Database Utilities** dialog and either the
**GeometryProperties** table or the **GCoordSystem** table is empty. In
the latter case, the **Assign** button is not visible on the dialog.

![0121367](0121367.png){#f660169 .hgdalloutputslinkedgeomediatemplate
height="267" width="335" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Coordinate Systems**

Lists all coordinate systems in the **Coordinate System** table. The
name is taken from the **name** field of the **GCoordSystem** table. A
default name (in the format **\<UnnamedN\>** where N is an integer
from 1) is given for a coordinate system if the **name** field is empty
for that coordinate system in the **Coordinate System** table. The
default coordinate system of the warehouse will have (**Default**)
appended at the end of the coordinate system name, and it will be
pre-selected.

**Description**

This is a read-only field that displays the description for the selected
coordinate system.

**New**

Click this option to display the **Define Coordinate System File**
dialog, which allows you to define a new coordinate system.

**Review**

Click this option to display the **Define Coordinate System File**
dialog in review mode for the selected coordinate system.

**Rename**

Click this option to display the **Rename Coordinate System** dialog,
which allows you to edit the name and description of the selected
coordinate system. You can also double click an entry in the
**Coordinate Systems** list box to rename a coordinate system.

**Set as Default**

Click this option to set the currently selected coordinate system as the
warehouse default coordinate system. The coordinate system assigned as
the default will have the (**Default**) notation appended to its name,
and the previous default coordinate system, if any, will lose the
(**Default**) notation. No action is taken if the selected coordinate
system is already the default. Default coordinate system information is
stored in the GPARAMETERS metadata table in Oracle, SQL Server and
PostGIS.  In Access, it is stored as part of the database properties.

**Assign**

Click to assign the selected coordinate system to the feature class
geometry highlighted on the **Assign Coordinate System** dialog.

**Close**

Click to dismiss the dialog and to return to the **Assign Coordinate
System** dialog.

To change the name or description of a coordinate system, double click
on the coordinate system name in the **Select Coordinate System**
dialog.  The **[Rename Coordinate
System](edit_coordinate_system_dialog_box.htm "Rename Coordinate System Dialog Box"){#h121368
.jumptemplate target="_self"}** dialog will be displayed, allowing you
to enter the new name and description.

To delete a coordinate system, select the coordinate system from the
**Coordinate Systems** list box, and press the DELETE key.  A
confirmation message is displayed.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You will not be allowed to delete
a coordinate system that is being referenced by feature classes.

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
| [Attributes Tab](attributes_tab.htm){target="_self"}                                      |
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
