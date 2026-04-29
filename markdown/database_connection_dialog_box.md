### Database Connection Dialog Box {#t121341 .heading3}

Select **GeoMedia Desktop 2023** **\> Database Utilities** from
**Start** menu to display this dialog box, which allows you to enter the
connection information for the database to be modified. The dialog box
changes dynamically depending upon the type of database selected.

![DBConnectionOracle](0121342.png){#f660034
.hgdalloutputslinkedgeomediatemplate height="268" width="334" vspace="0"
hspace="0" align="bottom" border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Database type**

Select the database type -- Access, Oracle Object Model, SQL Server, SQL
Server Spatial, PostGIS, or GeoPackage**.**

**OK**

Click **OK** to connect to your chosen database.

**Cancel**

Click **Cancel** to dismiss the dialog box without connecting to any
database.

#### Access Database Specific Options {#access-database-specific-options .heading4}

**Access database name**

Enter or browse for the path and database file name.

#### Oracle Object Model Database Specific Options {#oracle-object-model-database-specific-options .heading4}

**User Name**

Enter your user name.

**Password**

Enter your password.

**Host string**

Enter the host string.

**Use Oracle Database Authentication**

Selecting this option will enable **User Name**, **Password**, and
**Database** (host) fields, which you must fill in to connect to the
Oracle schema.

**Use Windows Authentication**

Selecting this option will use the Windows authenticated user name and
password to connect to the Oracle schema.

#### SQL Server / SQL Server Spatial Database Specific Options {#sql-server-sql-server-spatial-database-specific-options .heading4}

**Login**

Enter your user name.

**Password**

Enter your password.

**Database**

Enter your database name.

**Server**

Enter the name of the SQL server.

**Use Windows Authentication**

Selecting this option will use the Windows authenticated user name and
password to connect to the SQL Server database.

**Use SQL Server Authentication**

Selecting this option will enable the Login, Password, and Database
fields, which you must fill in to connect to the SQL Server database.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you are using MSSQL with
single-user databases, you can connect as an MSSQL user designated as
the Database Owner. If your installation of MSSQL is enterprise based
and has multiple users accessing the same database, all operations in
**Database Utilities** must be done using the MSSQL database
administrator account.

#### PostGIS Database Specific Options {#postgis-database-specific-options .heading4}

**Host**

Enter your host name.

**Port**

Enter the port number.

**Database**

Enter your database name.

**User Name**

Enter your user name.

**Password**

Enter your password.

**Service**

Enter your service.

GeoPackage Database Specific Options

**GeoPackage database file**

Enter or browse for the path and database file name.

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
