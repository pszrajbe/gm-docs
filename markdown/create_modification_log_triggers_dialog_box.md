### Create Modification Log Triggers Dialog Box {#t121375 .heading3}

Click **Create Modification Log Triggers** on the **Database Utilities**
dialog box to display this dialog box, which shows the list of
table-based feature classes in the **Gfeatures** table that do not have
a modification log trigger. This dialog box allows you to select tables
and to create modification log triggers for those tables This process is
available only in the Oracle environment. These triggers are used to
update the MODIFICATIONLOG and MODIFIEDTABLES tables in GDOSYS, which in
turn notify GeoMedia of any updates made to the specified feature class
by any process outside of GeoMedia.

![0121376](0121376.png){#f660193 .hgdalloutputslinkedgeomediatemplate
height="279" width="286" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Feature Classes**

Feature classes will appear in the list only if they are tables and if
they do not already have modification log triggers defined. The list
will not show the views because you cannot define a trigger on a view.
The current mechanism that is followed in defining the trigger is
"TableName+GMT".  If a trigger with this format already exists, the
feature class will not be shown in the list.

**OK**

Click to dismiss the dialog box and to create the modification log
triggers.

**Cancel**

Click to dismiss the dialog box without creating modification log
triggers.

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
| [Select Coordinate System Dialog                                                          |
| Box](select_coordinate_system_dialog_box.htm){target="_self"}                             |
|                                                                                           |
| [Rename Coordinate System Dialog                                                          |
| Box](edit_coordinate_system_dialog_box.htm){target="_self"}                               |
|                                                                                           |
| [Supporting Topics](121397.htm){target="_self"}                                           |
|                                                                                           |
| [About Hexagon](573725_2.htm){target="_self"}                                             |
+-------------------------------------------------------------------------------------------+
