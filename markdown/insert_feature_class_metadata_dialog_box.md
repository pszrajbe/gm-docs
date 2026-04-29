### Insert Feature Class Metadata Dialog Box {#t121346 .heading3}

After connecting to a database, select the **Insert Feature Class
Metadata** option on the **Database Utilities** dialog box to display
this dialog box. This dialog box allows you to select the tables for
which metadata is to be populated.

![InsertFeatureClassMetadata](0121347.png){#f660047
.hgdalloutputslinkedgeomediatemplate height="346" width="494" vspace="0"
hspace="0" align="bottom" border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Schemas**

For Oracle only, displays the list of schemas that you have the
privilege to access.

**Available tables/views**

Displays a list of tables/views that do not appear in the **Gfeatures**
table. For Oracle Object Model, the list displays all of the
tables/views that are in the schema you selected and which are not
present in the GDOSYS.GFEATURES table. After you select from the list,
use the arrow buttons to move the tables to the **Feature classes to
insert** field.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This utility supports AFM
warehouses and inserts the proper AFM-related metadata placeholders when
adding feature class metadata.

**Feature classes to insert**

Lists the tables (**Schema.Tablename** for Oracle Object Model) whose
metadata is to be inserted into the metadata tables. You can select
multiple tables (and tables from multiple schemas for Oracle Object
Model databases). Entries are ordered alphabetically. An entry moved to
this list is removed from the **Available tables/views** list. An entry
removed from this list will be placed back in the **Available
tables/views** list.

**Properties**

Select this option to display the **Feature Class Properties** dialog
box for the selected feature class in the **Feature classes to insert**
list box. This is only enabled when a single feature class is selected
in the **Feature classes to insert** list box.

**OK**

Select **OK** to populate the metadata.

**Cancel**

Click **Cancel** to dismiss the dialog box without populating the
metadata.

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
