### Create GDOSYS Schema (Metadata Tables) Dialog Box {#t121378 .heading3}

You must connect to Oracle using an account with DBA privileges in order
to use this command.  After connecting to a database, select the
**Create Metadata** **Tables** option on the **Database Utilities**
dialog box to display this dialog box for an Oracle Object database when
the GDOSYS schema does not already exist. This dialog box allows you to
enter the parameters to create the GDOSYS schema.

![CreateGDOSYSSchema](0121379.png){#f660192
.hgdalloutputslinkedgeomediatemplate height="308" width="263" vspace="0"
hspace="0" align="bottom" border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Profile**

Allows you to select the profile for the schema GDOSYS.  The DEFAULT is
the default value for the profile.

**Enter Password**

Allows you to define the password for the schema GDOSYS.  GDOSYS is the
default value.

**Confirm Password**

Allows you to define the password for the schema GDOSYS.  GDOSYS is the
default value.

**Tablespaces**

Allows you to specify the default and temporary tablespaces to be used
by the GDOSYS schema.

**Default**

Defaults to USERS.  If the USERS tablespace does not exist, it defaults
to SYSTEM.

**Temporary**

Defaults to TEMP.  If the TEMP tablespace does not exist, it defaults to
SYSTEM.

**OK**

Click **OK** to create the GDOSYS schema and the metadata tables. All
privileges on GDOSYS objects are granted to PUBLIC by default.

**Cancel**

Click **Cancel** to dismiss the dialog box without creating a GDOSYS
schema and metadata tables.

**CreateGDOSYS.sql**

The create GDOSYS schema command calls the *CreateGDOSYS.sql* script in
the *C:\\Program Files (x86)\\Common
Files\\Intergraph\\GeoMedia\\Scripts* folder. The database administrator
can make direct use of the script if required. Make any modifications to
a copy rather than to the original script in this folder.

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
