### Database Utilities Dialog Box {#t121344 .heading3}

Click **OK** on the **Database Connection** dialog box to display this
dialog box, which allows you to select from several different utilities.
The database connection type determines the enabling and disabling of
the various utilities.

### Dialog Box Options {#dialog-box-options .heading3}

**Database Connection**

Displays the current database connection.

**Change**

Allows you to switch database connections without exiting Database
Utilities.

**Insert Feature Class Metadata**

Enabled for all database types. Creates all necessary metadata for one
or more feature classes so that they are accessible in GeoMedia.

**Edit Feature Class Metadata**

Allows you to edit existing feature class metadata, without the need to
delete the feature class metadata and then re-insert the metadata.  If
the metadata tables do not exist, an error is displayed and the utility
exits.

**Delete Feature Class Metadata**

Enabled for all database types. Deletes all appropriate metadata
information for the selected feature class table(s).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Supports AFM warehouses, deleting
AFM-related metadata when a feature class is deleted and inserting the
proper AFM-related metadata placeholders when adding feature class
metadata via **Insert Feature Class Metadata**.

**Assign Coordinate System**

Enabled for all database types. Changes the coordinate system for the
selected feature class table(s) without modifying the underlying data
(no transformation occurs). This utility can also be used to assign a
default coordinate system to an existing warehouse.

**Create Metadata Tables**

Enabled for all database types. Creates all of the GeoMedia-required
metadata tables for the given database. This utility can also be used to
re-create any metadata tables that are missing or which have been
deleted accidentally. It is also used to update metadata from previous
releases.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This utility requires the named
geodetic datum field on GCoordSystem. This field must be added to the
warehouse metadata by using the **Create Metadata Tables** option before
any of the utilities will function.

**Clear Modification Log**

Enabled for all database types. Clears all of the entries in the
MODIFICATIONLOG table. The command also clears entries in the
MODIFIEDTABLES table if the table exists.

**Create Modification Log Triggers**

Enabled only for the **Oracle Object Model** database type. Creates the
modification log triggers on the selected feature class table(s).

**Create AFM Metadata Tables**

Enabled for all database types. Creates all of the AFM metadata tables
for the given database. This utility can also be used to re-create any
AFM metadata tables that are missing or which have been deleted
accidentally.

**Create LRS Metadata Tables**

Enabled for Access, Oracle Object Model, SQL Server, and SQL Server
Spatial database types, if the GeoMedia Transportation Manager product
is installed. Creates all of the LRS metadata tables for the given
database. This utility can also be used to re-create any LRS metadata
tables that are missing or which have been deleted accidentally.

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
