### Using Database Utilities with SQL Server Spatial (including SQL Azure) {#t436578 .heading3}

If you have an empty SQL Server database, you will need to create
metadata tables before you can create feature classes within your
database. If these tables do not exist, you will have to use the
****Create Metadata Tables**** tool to create the metadata tables. The
existence of the metadata tables is required in order to proceed. Once
these tables are created, you will not be prompted to create them again.
The only other way to create metadata in an empty MSSQL database is to
run the ****metadata.sql**** script, created by Export To MSSQL, in SQL
Profiler.  In either case, you need to be logged in as a user with
database administrative privileges.

For the SQL Server Spatial database, the ****Database Utilities**** and
their functions are as follows:

You can connect to a SQL Server spatial database using either Windows
domain authentication or SQL Server authentication. For best results,
all ****Database Utilities**** operations should be performed by a
database administrator login or by any user who has been assigned the
db_owner role.

In order to make a SQL Server connection to a SQL Server database with
TLS 1.2 encryption, the Microsoft® OLE DB Driver 18 for SQL Server® must
be downloaded and installed. To download the Microsoft® OLE DB Driver 18
for SQL Server®, visit
https://www.microsoft.com/en-us/download/details.aspx?id=56730, and
choose the corresponding MSI based on the operating system (x86 or x64).

****Clear Modification Log****---Clears all of the entries in the
ModificationLog table and in the ModifiedTables table (if the table
exists). In newer schemas, ModifiedTables is a view and is not affected.
The ModificationLog table stores all insert, delete, and update events
that have taken place on these tables. Over time, the
ModificationLog table can become large enough to degrade performance.
Thus, run this tool periodically in order to ensure optimal performance.
This operation is not undoable.

****Create Metadata Tables****---Creates all of the GeoMedia system
server and client metadata tables for native databases if metadata
tables do not exist. This utility can also be used to create any
metadata tables that are missing or which have been deleted
accidentally.

For new databases, select the ****Create Metadata Tables**** command
before attempting any other GeoMedia operation. Subsequent use of this
command will update existing metadata with the changes for the given
release (if any).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This function requires the named
geodetic datum field on GCoordSystem. This field must be added to the
warehouse metadata by using the ****Create Metadata Tables**** option
before any of the utilities will function.

****Insert Feature Class Metadata****---Allows you to re-create metadata
that was deleted with the ****Delete Feature Class Metadata**** utility
because the metadata was corrupted in some way. You can also use
****Insert Feature Class Metadata**** to add the appropriate metadata
for view or attribute tables that were created outside of GeoMedia
Desktop.

For tables or views created in SQL Server, use the ****Insert Feature
Class Metadata**** command to add the metadata required to see these as
feature classes in GeoMedia. The primary difference between the SQL
Server spatial data server and the standard SQL Server data server is
the assignment of the GDO geometry field and the native SRID value:

![NativeGeometeryField1](o389200.png){#f389200
.hgdalloutputslinkedgeomediatemplate height="150" width="507" vspace="0"
hspace="0" align="bottom" border="0"}

![NativeGeometeryField2](o389201.png){#f389201
.hgdalloutputslinkedgeomediatemplate height="182" width="545" vspace="0"
hspace="0" align="bottom" border="0"}

****Edit Feature Class Metadata****---Allows you to alter metadata
already entered for existing feature classes.

****Delete Feature Class Metadata****---Deletes all appropriate metadata
information for the selected feature class table(s). If significant DDL
modifications are going to be made to a table or view, the metadata
should first be deleted and then re-inserted after the modifications
have been made.

****Assign Coordinate System****---Allows you to assign a default
coordinate system to a new database or to re-assign coordinate systems
for existing feature classes. For existing feature classes, this command
changes the coordinate system assignment without changing the data. Use
discretion here; assigning an incorrect coordinate system can cause
problems when editing. Make sure the correct coordinate system is
assigned.

This command works in two different ways. If the schema is empty or
currently has no metadata assigned, this command will only allow you to
set a default coordinate system for the schema. If the schema contains
tables that have metadata already assigned, this command allows the
coordinate system to be changed for the selected feature classes.
Coordinate system changes here do not transform the data already stored.
They only assign a new coordinate system to the existing data. Using the
utility in this manner is meant to correct the following two conditions:

- The GCoordSystem table exists but has no records for a specific
  feature class.
- The GCoordSystem table has an incorrect entry for a specific feature
  class.

This tool also lets you review existing coordinate systems, create new
coordinate systems, rename coordinate system names and descriptions,
delete existing coordinate systems, assign a coordinate system to one or
more selected feature class geometries, and assign a default schema
coordinate system.

Take care when changing or altering coordinate systems. If a coordinate
system is assigned incorrectly, the data will be displayed in an
incorrect spatial location. Editing data in this state can lead to data
corruption. Make sure the correct coordinate system is assigned.

****Create Modification Log Triggers**** --- This function is disabled
when using SQL Server.

****Create AFM Metadata Tables**** - Creates all of the AFM metadata
tables for the database if the AFM metadata tables do not exist. It can
also be used to create any AFM metadata tables that are missing or which
have been deleted accidentally.

****Create LRS Metadata Tables**** - Creates all of the LRS metadata
tables for the database if the LRS metadata tables do not exist. It can
also be used to create any LRS metadata tables that are missing or which
have been deleted accidentally. If the GeoMedia Transportation Manager
has not been installed, this function is disabled.

To Connect to the SQL Server Database:

You can connect to SQL Server databases using either Windows domain
authentication or SQL Server authentication.

#### Using Windows Domain Authentication {#using-windows-domain-authentication .heading4}

If your installation of MSSQL is enterprise based and has multiple users
accessing the same database, all operations in ****Database
Utilities**** must be done using a MSSQL database administrator account.

1.  Select **GeoMedia Desktop 2023 \> Database Utilities** from
    **Start** menu to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340
    .jumptemplate target="_self"}** dialog.

2.  Select ****SQL Server**** as the database type on the ****Database
    Connection**** dialog.

    ![0436578](0436578.png){#f659988
    .hgdalloutputslinkedgeomediatemplate height="282" width="334"
    vspace="0" hspace="0" align="bottom" border="0"}

3.  Check the ****Use Windows authentication**** box.

    The ****Login**** and ****Password**** fields are disabled.

4.  Enter the database name and the server name.

5.  Click ****OK****.

#### Using SQL Server Authentication {#using-sql-server-authentication .heading4}

If you are using MSSQL with single user databases, you can connect as an
MSSQL user designated as Database Owner.

1.  Select ****GeoMedia Desktop 2023 \> Database Utilities**** from
    **Start** menu to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340_2
    .jumptemplate target="_self"}** dialog.

2.  Select ****SQL Server**** as the database type on the ****Database
    Connection**** dialog.

    ![DBConnectionSQLSeverSpatial_A](0436578a.png){#f659991
    .hgdalloutputslinkedgeomediatemplate height="282" width="334"
    vspace="0" hspace="0" align="bottom" border="0"}

3.  Uncheck the ****Use Windows authentication**** box.

    The ****Login**** and ****Password**** fields are enabled.

4.  Enter the login, password, database name, and server name.

5.  Click ****OK.****

#### To connect to the SQL Azure Database: {#to-connect-to-the-sql-azure-database .heading4}

You can connect to SQL Server databases using SQL Server authentication
only.

Using SQL Server Authentication

1.  Select **GeoMedia Desktop 2023 \> Database Utilities** from
    **Start** menu to display the Database Connection dialog.

2.  Select SQL Server or SQL Server Spatial as the database type on the
    Database Connection dialog. Enter the SQL Azure Server name (i.e.
    vye5qfw9w8.database.windows.net)

    ![GM_DbUtil_Azure](gm_dbutil_azure.png){#f750008
    .hgdalloutputslinkedgeomediatemplate height="292" width="344"
    vspace="0" hspace="0" align="bottom" border="0"}

3.  Uncheck the Use Windows authentication box.

    The Login and Password fields are enabled.

4.  Enter the login, password, database name, and server name.

5.  Click ****OK****.

To Re-create Feature Class Metadata

Use ****Delete Feature Class Metadata**** with ****Insert Feature Class
Metadata**** if changes are made to the definition of an existing
table/view in the database. To add new feature class metadata for a view
or attribute table, use only ****Insert Feature Class Metadata****. If
you need to make modifications to existing metadata, use ****Edit
Feature Class Metadata****.

1.  Connect to the SQL server database.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343
    .jumptemplate target="_self"}** dialog is displayed. The ****Create
    Modification Log Triggers**** option is disabled when using SQL
    Server.

2.  If you want to update or modify an existing table, select ****Delete
    Feature Class Metadata.**** If you want to re-create feature class
    metadata that has already been deleted, go to Step 4. If you have
    either a graphic or non-graphic view that you want to add, go to
    Step 4.

3.  On the **[Delete Feature Class
    Metadata](delete_feature_class_metadata_dialog_box.htm "Delete Feature Class Metadata Dialog Box"){#h121385
    .jumptemplate target="_self"}** dialog, select the feature classes
    for which the metadata will be deleted, and click ****OK.****

4.  Select ****Insert Feature Class Metadata**** to display the
    **[Insert Feature Class
    Metadata](insert_feature_class_metadata_dialog_box.htm "Insert Feature Class Metadata Dialog Box"){#h121345
    .jumptemplate target="_self"}** dialog.

5.  Select the tables for which metadata is to be created.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You need to
    determine which tables to display. Performing an insert of all
    tables will potentially write tables into the metadata that are not
    intended to be exposed in GeoMedia Desktop or GeoMedia WebMap.

    If the field data type is to be changed to AutoNumber, a dialog will
    be displayed advising you to alter the identity increment property
    within SQL server to allow for the auto increment.

6.  Optional: Click ****Properties**** on the ****Insert Feature Class
    Metadata**** dialog to define the properties for the table and for
    the fields of that table. If you do not define any of the
    characteristics of the table or the fields, all defaults will be
    populated in the metadata tables.

    The **[Feature Class
    Properties](feature_class_properties_dialog_box.htm "Feature Class Properties Dialog Box"){#h121348
    .jumptemplate target="_self"}** dialog generally displays three tabs
    --- ****General, Attributes,**** and ****Geometry**** --- that allow
    you to define the properties for the table and fields. If the
    feature is non- graphic, only the ****General**** and
    ****Attributes**** tabs are available.

7.  Click ****OK****.

8.  If there is at least one graphic table in the list of selected
    tables, then you will be prompted for a coordinate system.  

    The **[Select Coordinate
    System](select_coordinate_system_dialog_box.htm "Select Coordinate System Dialog Box"){#h121365
    .jumptemplate target="_self"}** dialog is displayed.

9.  Select a coordinate system, or create a new coordinate system; and
    then click ****Assign**** on the ****Select Coordinate System****
    dialog.

    The metadata tables are populated with the required values, and all
    graphic tables listed in the ****Feature Classes to Insert**** field
    will be assigned the coordinate system selected in the previous
    step.

To Assign a Coordinate System

Use ****Assign Coordinate System**** to change the coordinate system for
selected feature classes.

1.  Connect to the SQL Server database.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_2
    .jumptemplate target="_self"}** dialog is displayed.

2.  Select ****Assign**** ****Coordinate System****.

    The **[Assign Coordinate
    System](assign_coordinate_system_dialog_box.htm "Assign Coordinate System Dialog Box"){#h121371
    .jumptemplate target="_self"}** dialog is displayed.

3.  Select one or more feature class geometry fields, and click
    ****Select Coordinate System****.

    The **[Select Coordinate
    System](select_coordinate_system_dialog_box.htm "Select Coordinate System Dialog Box"){#h121365_2
    .jumptemplate target="_self"}** dialog is displayed.

4.  Select the coordinate system to assign, or create a new coordinate
    system; and then click ****Assign****. (You can define the same
    coordinate system for all the tables or different coordinate systems
    for different tables. You can select different coordinate systems
    for different geometry fields of the same table.)

    The ****Assign Coordinate System**** dialog is displayed with the
    ****Coordinate System**** field populated.

5.  Click ****OK****.

    Coordinate system information is updated, and the ****Assign
    Coordinate System**** dialog is dismissed.

To Clear the Modification Log

Do not perform this action if there are GeoMedia Desktop users who are
currently connected and who are editing features.

1.  Connect to the SQL Server database.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_3
    .jumptemplate target="_self"}** dialog is displayed.

2.  Click ****Clear Modification Log**** to clear the modification log
    table.

    A confirmation message is displayed.

****To Create Metadata Tables****

****Create Metadata Tables**** creates all of the GeoMedia system
metadata tables. This utility can also be used if some of the metadata
tables are missing or have been deleted accidentally. In such a case,
the utility creates all of the missing metadata elements.

1.  Connect to the SQL Server database.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_4
    .jumptemplate target="_self"}** dialog is displayed.

2.  Click ****Create Metadata Tables**** to create the metadata tables.

    The [metadata
    tables](metadata_table_processing_results_for_sql_server.htm "Metadata Table Processing Results for SQL Server"){#h121393
    .jumptemplate target="_self"} are created. When the processing is
    complete, a message is displayed.

    If there are no changes to the GeoMedia metadata system, the
    following message is displayed:

    ![0121380](0121380.png){#f659992
    .hgdalloutputslinkedgeomediatemplate height="161" width="421"
    vspace="0" hspace="0" align="bottom" border="0"}

    If there are changes to the GeoMedia metadata system, the following
    message is displayed:

    ![DBUtilitiesMessage2](0121381.png){#f659993
    .hgdalloutputslinkedgeomediatemplate height="161" width="384"
    vspace="0" hspace="0" align="bottom" border="0"}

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
