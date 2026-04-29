### Using Database Utilities with Access {#t121383 .heading3}

For the Access database, the ****Database Utilities**** and their
functions are as follows:

****Clear Modification Log**** - Clears all of the entries in the
ModificationLog table and in the ModifiedTables table. ModifiedTables
stores the names of the tables that have been modified, and
ModificationLog stores all insert, delete, and update events that have
taken place on these tables. Over time, these two tables (particularly
the ModificationLog table) can become large enough to degrade
performance. Thus, run this tool periodically in order to ensure optimal
performance. This operation is not undoable.

****Create Metadata Tables**** - Creates all of the GeoMedia-required
metadata tables for native databases if metadata tables do not exist. If
the metadata already exists, this utility will update the metadata to
the current version. It can also be used to create any metadata tables
that are missing or which have been deleted accidentally.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  The new NamedGeodeticDatum column
is now required in GCoordSystem. This field must be added to the
warehouse metadata by using the ****Create Metadata Tables**** option
before any of the utilities will function.

****Insert Feature Class Metadata**** - Allows you to add metadata for
tables created outside of GeoMedia or to re- create metadata that was
deleted with the ****Delete Feature Class Metadata**** utility.

****Edit Feature Class Metadata**** - Allows you to edit the existing
metadata entries for feature classes. This edits only existing metadata.
Changes made to the underlying table definition cannot be added here.

****Delete Feature Class Metadata**** - Deletes all appropriate metadata
information for the selected feature class table(s).

****Assign Coordinate System**** - This command works in two different
ways.  If the schema is empty or currently has no metadata assigned,
this command will only allow you to set a default coordinate system for
the schema. If the schema contains tables that have metadata already
assigned, this command allows the coordinate system to be changed for
the selected feature classes.  Coordinate system changes here do not
transform the data already stored; they only assign a new coordinate
system to the existing data.  Using the utility in this manner is meant
to correct the following two conditions:

- The GCOORDSYSTEM table exists but has no records for a specific
  feature class.
- The GCOORDSYSTEM table has an incorrect entry for a specific feature
  class.

This tool also lets you review existing coordinate systems, create new
coordinate systems, delete existing coordinate systems, assign a
coordinate system to one or more selected feature class geometries, and
assign a default schema coordinate system.

Take care when changing or altering coordinate systems. If a coordinate
system is assigned incorrectly, the data will be displayed in an
incorrect spatial location.  Editing data in this state can lead to data
corruption. Make sure the correct coordinate system is assigned.

****Create Modification Log Triggers**** - This function is disabled
when using Access.

****Create AFM Metadata Tables**** - Creates all of the AFM metadata
tables for the database if the AFM metadata tables do not exist. It can
also be used to create any AFM metadata tables that are missing or which
have been deleted accidentally.

****Create LRS Metadata Tables**** - Creates all of the LRS metadata
tables for the database if the LRS metadata tables do not exist. It can
also be used to create any LRS metadata tables that are missing or which
have been deleted accidentally. If the GeoMedia Transportation Manager
has not been installed, this function is disabled.

To Re-create Feature Class Metadata

Use ****Delete Feature Class Metadata**** with ****Insert Feature Class
Metadata**** if changes are made to the definition of an existing table
in the database without using ****Feature Class Definition****. To add
new feature class metadata for an attribute table, use only ****Insert
Feature Class Metadata****. If you need to make modifications to
existing metadata, use ****Edit Feature Class Metadata.****

1.  Select ****GeoMedia Desktop 2023 \> Database Utilities**** from
    **Start** menu to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340
    .jumptemplate target="_self"}** dialog box.

    ![DBConnectionAccess](0121384.png){#f659757
    .hgdalloutputslinkedgeomediatemplate height="193" width="285"
    vspace="0" hspace="0" align="bottom" border="0"}

2.  Select ****Access**** as the database type, and enter the database
    connection information.

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343
    .jumptemplate target="_self"}** dialog box is displayed. The
    ****Create Modification Log Triggers**** option is disabled when
    using Access.

4.  If you want to re-create feature class metadata that has already
    been deleted, go to Step 6. If you want to modify an existing table,
    select ****Delete Feature Class Metadata.****

5.  On the ****[Delete Feature Class
    Metadata](delete_feature_class_metadata_dialog_box.htm "Delete Feature Class Metadata Dialog Box"){#h121385
    .jumptemplate target="_self"}**** dialog box, select the feature
    classes for which the metadata will be deleted, and click
    ****OK.****

6.  Select ****Insert Feature Class Metadata****.

    The **[Insert Feature Class
    Metadata](insert_feature_class_metadata_dialog_box.htm "Insert Feature Class Metadata Dialog Box"){#h121345
    .jumptemplate target="_self"}** dialog box is displayed.

7.  Select the table(s) for which metadata is to be created.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You need to
    determine which tables to display. Performing an insert of all
    tables will potentially write tables into the metadata that are not
    intended to be exposed in GeoMedia Desktop or GeoMedia WebMap.

8.  Optional: Click ****Properties**** on the ****Insert Feature Class
    Metadata**** dialog box to define the properties for the table and
    for the fields of that table. If you do not define any of the
    characteristics of the table or the fields, all defaults will be
    populated in the metadata tables.

    The **[Feature Class
    Properties](feature_class_properties_dialog_box.htm "Feature Class Properties Dialog Box"){#h121348
    .jumptemplate target="_self"}** dialog box displays three tabs -
    ****General, Attributes,**** and ****Geometry**** - that allow you
    to define the properties for the table and fields.

9.  Click ****OK****.

    If there is at least one graphic table in the list of selected
    tables, then you will be prompted for a coordinate system.

10. Select a coordinate system, or create a new coordinate system, and
    then click ****Assign**** on the ****Select Coordinate System****
    dialog box.

    The metadata tables are populated with the required values, and all
    graphic tables listed in the Feature classes to insert field will be
    assigned the coordinate system selected in the previous step.

To Assign a Coordinate System

Use ****Assign Coordinate System**** to change the coordinate system for
the selected feature class(es).

1.  Select **GeoMedia Desktop 2023** **\> Database Utilities** from
    **Start** menu to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340_2
    .jumptemplate target="_self"}** dialog box.

2.  Select ****Access**** as the database type, and enter the database
    connection information.

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_2
    .jumptemplate target="_self"}** dialog box is displayed. The
    ****Create Modification Log Triggers**** option is disabled when
    using Access.

4.  Select ****Assign**** ****Coordinate System****.

    The ****[Assign Coordinate
    System](assign_coordinate_system_dialog_box.htm "Assign Coordinate System Dialog Box"){#h121371
    .jumptemplate target="_self"}**** dialog box is displayed.

5.  Select one or more feature class geometry fields, and click
    ****Select Coordinate System****.

    The **[Select Coordinate
    System](select_coordinate_system_dialog_box.htm "Select Coordinate System Dialog Box"){#h121365
    .jumptemplate target="_self"}** dialog box is displayed.

6.  Select the coordinate system to assign, or create a new coordinate
    system; and then click ****Assign****. (You can define the same
    coordinate system for all the tables or different coordinate systems
    for different tables. You can select different coordinate systems
    for different geometry fields of the same table.)

    The ****Assign Coordinate System**** dialog box is displayed with
    the ****Coordinate System**** field populated.

7.  Click ****OK****.

    Coordinate system information is updated, and the ****Assign
    Coordinate System**** dialog box is dismissed.

To Clear the Modification Log

1.  Select ****GeoMedia Desktop 2023 \> Database Utilities**** from
    **Start** menu. to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340_3
    .jumptemplate target="_self"}** dialog box.

2.  Select ****Access**** as the database type, and enter the database
    connection information.

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_3
    .jumptemplate target="_self"}** dialog box is displayed. The
    ****Create Modification Log Triggers**** option is disabled when
    using Access.

4.  Click ****Clear Modification Log**** to clear the modification log
    table.

    A confirmation message is displayed.

****To Create Metadata Tables****

****Create Metadata Tables**** creates all of the GeoMedia system
metadata tables. This utility can also be used if some of the metadata
tables are missing or have been deleted accidentally. In such a case,
the utility creates all of the missing metadata elements.

1.  Select ****GeoMedia Desktop 2023 \> Database Utilities**** from
    **Start** menu to display the **Database Connection** dialog box.

2.  Select ****Access**** as the database type, and enter the database
    connection information.

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_4
    .jumptemplate target="_self"}** **** dialog box is displayed.

4.  Click ****Create Metadata Tables**** to create the metadata tables.

    The [metadata
    tables](metadata_table_processing_results_for_access.htm "Metadata Table Processing Results for Access"){#h121388
    .jumptemplate target="_self"} are created.  When the processing is
    complete, a message is displayed.

    If there are no changes to the GeoMedia metadata system, the
    following message is displayed:

    ![0121380](0121380.png){#f659834
    .hgdalloutputslinkedgeomediatemplate height="161" width="421"
    vspace="0" hspace="0" align="bottom" border="0"}

    If there are changes to the GeoMedia metadata system, the following
    message is displayed:

    ![DBUtilitiesMessage2](0121381.png){#f659837
    .hgdalloutputslinkedgeomediatemplate height="161" width="384"
    vspace="0" hspace="0" align="bottom" border="0"}-

+-------------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                                  |
|                                                                                           |
| [Overview of the Database Utilities](database_utilities.htm){target="_self"}              |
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
| [Create Modification Log Triggers Dialog                                                  |
| Box](create_modification_log_triggers_dialog_box.htm){target="_self"}                     |
|                                                                                           |
| [Supporting Topics](121397.htm){target="_self"}                                           |
|                                                                                           |
| [About Hexagon](573725_2.htm){target="_self"}                                             |
+-------------------------------------------------------------------------------------------+
