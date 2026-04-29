### Using Database Utilities with the Oracle Object Model {#t121339 .heading3}

The first time you use ****Database Utilities**** with an Oracle
database instance, you will need to connect as a system database
administrator (DBA) or as system/manager in order to create and populate
the required GDOSYS metadata schema. The GDOSYS schema is required for
commands in ****Database Utilities**** and for all database read-write
operations using GeoMedia. If the GDOSYS schema does not exist in your
Oracle database, you need to use the ****Create Metadata Tables**** tool
to create the GDOSYS schema. The existence of the GDOSYS schema is
required in order to proceed.

If GDOSYS already exists, you will need to connect to Oracle using the
GDOSYS login and select ****Create Metadata Tables**** to update GDOSYS
to the current version of GeoMedia. The existence of the GDOSYS schema
is required in order to proceed.

For the Oracle Spatial Object Model, the ****Database Utilities**** and
their functions are as follows:

****Clear Modification Log****---Clears all of the entries in the
GDOSYS.MODIFICATIONLOG table and in the GDOSYS.MODIFIEDTABLES table.
GDOSYS.MODIFIEDTABLES stores the names of the tables that have been
modified, and GDOSYS.MODIFICATIONLOG stores all insert, delete, and
update events that have taken place on these tables. Over time, these
two tables (particularly the MODIFICATIONLOG) can become large enough to
degrade performance. Thus, run this tool periodically in order to ensure
optimal performance. This operation is not undoable. For best results,
you should handle this at the database level by scheduling a job to
truncate the GDOSYS.MODIFICATIONLOG at regular intervals.

****Create Metadata Tables****---Creates the GDOSYS schema and
associated database objects if the schema does not already exist. If the
schema already exists, this utility will update the schema to the latest
version. This utility can also be used to create any metadata tables
that are missing or which have been deleted accidentally. It will also
update existing GDOSYS schemas to the current version.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The NAMEDGEODETICDATUM field is
now required in the GDOSYSGCOORDSYSTEM table. This field must be added
to the warehouse metadata using the ****Create Metadata Tables****
option before any of the utilities will function.

****Insert Feature Class Metadata****---Creates all necessary metadata
for one or more feature classes so that they are accessible in GeoMedia.
This tool supports the following two main workflows:

- Creating metadata for a native database that contains features not
  created using GeoMedia. All tables and views that are to be visible in
  GeoMedia must be added to the metadata. This includes both graphic and
  nongraphic tables/views. Only tables/views that currently have no
  associated metadata will show up for the selected schema. Use this
  tool to assign the feature type (point, line, area, compound, and
  nongraphic), the visible columns, the primary geometry column, and the
  coordinate system for the selected graphic tables (feature classes).
- Re-creating metadata that was deleted with the ****Delete Feature
  Class Metadata**** utility because the metadata was corrupted or the
  underlying table was changed.

****Edit Feature Class Metadata****---Allows you to edit the existing
metadata entries for feature classes.  This edits only existing
metadata.  This command will not update metadata for changes made to the
underlying table definition. Changes to the table definition will
require deleting the existing metadata and reinserting it.

****Delete Feature Class Metadata****---Deletes all appropriate metadata
information for the selected feature class table(s).

****Assign Coordinate System****---This command works in two different
ways.  If the schema is empty or currently has no metadata assigned,
this command will only allow you to set a default coordinate system for
the schema. If the schema contains tables that have metadata already
assigned, this command allows the coordinate system to be changed for
the selected feature classes.  Coordinate system changes here do not
transform the data already stored; they only assign a new coordinate
system to the existing data.  Using the utility in this manner is meant
to correct the following two conditions:

- The GDOSYS.GCOORDSYSTEM table exists but has no records for a specific
  feature class.
- The GDOSYS.GCOORDSYSTEM table has an incorrect entry for a specific
  feature class.

This tool also lets you review existing coordinate systems, create new
coordinate systems, rename coordinate systems and descriptions, delete
existing coordinate systems, assign a coordinate system to one or more
selected feature class geometries, and assign a default schema
coordinate system.

Take care when changing or altering coordinate systems. If a coordinate
system is assigned incorrectly, the data will be displayed in an
incorrect spatial location. Editing data in this state can lead to data
corruption. Make sure the correct coordinate system is assigned.

****Create Modification Log Triggers**** --- Checks for the existence of
the triggers for modification logging. If they do not exist, then it
creates the modification log triggers on the selected feature class(es).
These modification log triggers allow for the tracking of changes made
to a specific feature table outside of GeoMedia. The tables affected are
stored in GDOSYS.MODIFIEDTABLES, and the changes are tracked in the
GDOSYS.MODIFICATONLOG table. Modification log triggers only apply to
table-based feature classes.  For external modification of views, the
view's base table triggers need to be manually modified with the view
information.

****Create AFM Metadata Tables**** - Creates all of the AFM metadata
tables for the database if the AFM metadata tables do not exist, and
updates GDOSYS. The GDOSYS schema must already exist in order to create
AFM metadata tables. It can also be used to create any AFM metadata
tables that are missing or which have been deleted accidentally.

****Create LRS Metadata Tables**** - Creates all of the LRS metadata
tables for the database if the LRS metadata tables do not exist, and
updates GDOSYS. The GDOSYS schema must already exist in order to create
AFM metadata tables. It can also be used to create any LRS metadata
tables that are missing or which have been deleted accidentally. If the
GeoMedia Transportation Manager has not been installed, this function is
disabled.

To Create and Populate Feature Class Metadata

Use the ****Insert Feature Class Metadata**** utility to re-create
metadata that was deleted with the ****Delete Feature Class Metadata****
utility or to insert new metadata for tables or views that were created
outside of GeoMedia Professional.  In order to insert feature class
metadata, you must connect to the schema that owns the tables or views
to be inserted.

1.  Select **GeoMedia Desktop 2023** **\> Database Utilities** from
    **Start** menu. to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340
    .jumptemplate target="_self"}** dialog box.

2.  Select the ****Oracle Object Model**** database type, and enter the
    database connection information.

    ![0121342](0121342.png){#f660025
    .hgdalloutputslinkedgeomediatemplate height="268" width="334"
    vspace="0" hspace="0" align="bottom" border="0"}

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343
    .jumptemplate target="_self"}** dialog box is displayed.

4.  Select ****Insert Feature Class Metadata**** to display the
    ****[Insert Feature Class
    Metadata](insert_feature_class_metadata_dialog_box.htm "Insert Feature Class Metadata Dialog Box"){#h121345
    .jumptemplate target="_self"}**** dialog box.

5.  Select the tables and schemas for which metadata is to be created.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}You need to
    determine which tables are to be displayed in GeoMedia Desktop or
    GeoMedia WebMap. Performing an insert of all tables will potentially
    write tables into the metadata that are not intended to be exposed
    in GeoMedia Desktop or GeoMedia WebMap.

6.  Optional: Click ****Properties**** on the ****Insert Feature Class
    Metadata**** dialog box to define the properties for the table and
    for the fields of that table. If you do not define any of the
    characteristics of the table or the fields, all defaults will be
    populated in the metadata tables. If there is existing geometry data
    in the table then the default geometry type is determined by
    checking the GTYPE of the existing Oracle geometry objects. If there
    is no geometry data then the geometry type will be set to
    SpatialAny.

    The **[Feature Class
    Properties](feature_class_properties_dialog_box.htm "Feature Class Properties Dialog Box"){#h121348
    .jumptemplate target="_self"}** dialog box displays three tabs ---
    ****General, Attributes****, and ****Geometry**** --- that allow you
    to define the properties for the table and fields.

7.  Click ****OK****.

    If there is at least one graphic table in the list of selected
    tables, then you will be prompted for a coordinate system. The
    **[Select Coordinate
    System](select_coordinate_system_dialog_box.htm "Select Coordinate System Dialog Box"){#h121365
    .jumptemplate target="_self"}** dialog box is displayed.

8.  Select a coordinate system, or create a new coordinate system; and
    then click ****Assign**** on the ****Select Coordinate System****
    dialog box.

    The command will check for Oracle's required metadata in the
    USER_SDO_GEOM_METADATA view.  If it is missing then it will be
    populated using either the default dimension information found in
    the GParameters table or the dimension and SRID information for
    existing geometry objects.

    The metadata tables are populated with the required values, and all
    graphic tables listed in the ****Feature classes to insert**** field
    will be assigned the coordinate system selected in the previous
    step.

To Re-create Feature Class Metadata

Use ****Delete Feature Class Metadata**** with ****Insert Feature Class
Metadata**** if changes are made to the definition of an existing
table/view in the database. To add new feature class metadata for a view
or attribute table, use only ****Insert Feature Class Metadata****. If
you need to make modifications to existing metadata, use ****Edit
Feature Class Metadata****.

1.  Select **GeoMedia Desktop 2023** **\> Database Utilities** from
    **Start** menu to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340_2
    .jumptemplate target="_self"}** dialog box.

    ![DBConnectionOracle](0121342.png){#f660026
    .hgdalloutputslinkedgeomediatemplate height="268" width="334"
    vspace="0" hspace="0" align="bottom" border="0"}

2.  Select the ****Oracle Object Model**** database type, and enter the
    database connection information.

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_2
    .jumptemplate target="_self"}** dialog box is displayed.

4.  If you want to re-create feature class metadata that has already
    been deleted, go to Step 6. If you want to modify an existing table,
    select ****Delete Feature Class Metadata****.

5.  On the ****Delete Feature Class Metadata**** dialog box, select the
    feature classes for which the metadata will be deleted, and click
    ****OK****.

6.  Select ****Insert Feature Class Metadata****.

    The **[Insert Feature Class
    Metadata](insert_feature_class_metadata_dialog_box.htm "Insert Feature Class Metadata Dialog Box"){#h121345_2
    .jumptemplate target="_self"}** **** dialog box is displayed.

7.  Select the table(s) for which metadata is to be created.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You need to
    determine which tables to display. Performing an insert of all
    tables will potentially write tables into the metadata that are not
    intended to be exposed in GeoMedia Desktop or GeoMedia WebMap.

8.  Optional: Click ****Properties**** on the ****Insert Feature Class
    Metadata**** dialog box to define the properties for the table and
    the fields of that table. If you do not define any of the
    characteristics of the table or the fields, all defaults will be
    populated in the metadata tables.

    The **[Feature Class
    Properties](feature_class_properties_dialog_box.htm "Feature Class Properties Dialog Box"){#h121348_2
    .jumptemplate target="_self"}** dialog box displays three tabs ---
    ****General, Attributes****, and ****Geometry**** --- that allow you
    to define the properties for the table and fields.

9.  Click ****OK****.

    If there is at least one graphic table in the list of selected
    tables, then you will be prompted for a coordinate system. The
    **[Select Coordinate
    System](select_coordinate_system_dialog_box.htm "Select Coordinate System Dialog Box"){#h121365_2
    .jumptemplate target="_self"}** dialog box is displayed.

10. Select a coordinate system, or create a new coordinate system; and
    then click ****Assign**** on the ****Select Coordinate System****
    dialog box.

    The metadata tables are populated with the required values, and all
    graphic tables listed in the ****Feature classes to insert**** field
    will be assigned the coordinate system selected in the previous
    step.

To Assign a Coordinate System

Use ****Assign Coordinate System**** to review or to change the
coordinate system for a selected feature class.

1.  Select **GeoMedia Desktop 2023** **\> Database Utilities** from
    **Start** menu to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340_3
    .jumptemplate target="_self"}** dialog box.

2.  Select the ****Oracle Object Model**** database type, and enter the
    database connection information.

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_3
    .jumptemplate target="_self"}** dialog box is displayed.

4.  Select ****Assign**** ****Coordinate System****.

    The **[Assign Coordinate
    System](assign_coordinate_system_dialog_box.htm "Assign Coordinate System Dialog Box"){#h121371
    .jumptemplate target="_self"}** dialog box is displayed.

5.  Select one or more feature class geometry fields, and click the
    ****Select Coordinate System**** button.

    The **[Select Coordinate
    System](select_coordinate_system_dialog_box.htm "Select Coordinate System Dialog Box"){#h121365_3
    .jumptemplate target="_self"}** **** dialog box is displayed.

6.  Select the coordinate system to assign, and click ****Assign****.
    (You can define the same coordinate system for all the tables or
    different coordinate systems for different tables. You can select
    different coordinate systems for different geometry fields of the
    same table.)

    The ****Assign Coordinate System**** dialog box is displayed with
    the Coordinate System field populated with the assigned coordinate
    system for all the selected feature classes.

7.  Click ****OK****.

    Coordinate system information is updated, and the Assign Coordinate
    System dialog box is dismissed.

To Create Modification Log Triggers

Use ****Create Modification Log Triggers**** to create modification log
triggers for feature classes that do not have modification log triggers.

1.  Select **GeoMedia Desktop 2023 \> Database Utilities** from
    **Start** menu to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340_4
    .jumptemplate target="_self"}** dialog box.

2.  Select the ****Oracle Object Model**** database type, and enter the
    database connection information.

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_4
    .jumptemplate target="_self"}** dialog box is displayed.

4.  Click ****Create Modification Log Triggers****.

    The **[Create Modification Log
    Triggers](create_modification_log_triggers_dialog_box.htm "Create Modification Log Triggers Dialog Box"){#h121374
    .jumptemplate target="_self"}** dialog box is displayed showing the
    list of the tables in the GDOSYS.GFEATURES table that do not have
    modification log triggers. The list box will not show the views, and
    you cannot define a trigger on a view.

5.  Select one or more feature classes, and click ****OK**** to create
    the modification log triggers.

To Clear the Modification Log

Do not perform this action if there are GeoMedia Desktop users who are
currently connected and who are editing features contained in the GDOSYS
metadata.

1.  Select **GeoMedia Desktop 2023 \> Database Utilities** from
    **Start** menu to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340_5
    .jumptemplate target="_self"}** dialog box.

2.  Select the ****Oracle Object Model**** database type, and enter the
    database connection information.

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_5
    .jumptemplate target="_self"}** dialog box is displayed.

4.  Click ****Clear Modification Log Trigger**** to clear the
    modification log.

    A confirmation message is displayed.

To Create Metadata Tables

****Create Metadata Tables**** creates all of the GeoMedia system
metadata tables. This utility can also be used if some of the metadata
tables are missing or have been deleted accidentally. In such a case,
the utility creates all of the missing metadata elements.

1.  Select **GeoMedia Desktop 2023 \> Database Utilities** from
    **Start** menu to display the **[Database
    Connection](database_connection_dialog_box.htm "Database Connection Dialog Box"){#h121340_6
    .jumptemplate target="_self"}** dialog box.

2.  Select the ****Oracle Object Model**** database type, and enter the
    database connection information. To create the metadata schema, you
    must connect as the DBA user.

3.  Click ****OK****.

    The **[Database
    Utilities](database_utilities_dialog_box.htm "Database Utilities Dialog Box"){#h121343_6
    .jumptemplate target="_self"}** dialog box is displayed.

4.  Click ****Create Metadata Tables**** to create the metadata tables.

    The utility verifies that the GDOSYS schema already exists, and if
    it does, it creates the [metadata
    tables](create_gdosys_schema_metadata_tables_dialog_box.htm "Create GDOSYS Schema (Metadata Tables) Dialog Box"){#h121377
    .jumptemplate target="_self"} that are missing.

    If the GDOSYS schema does not already exist, the **[Create Metadata
    Tables](create_gdosys_schema_metadata_tables_dialog_box.htm "Create GDOSYS Schema (Metadata Tables) Dialog Box"){#h121377_2
    .jumptemplate target="_self"}** **** dialog box is displayed.  If
    you do not have sufficient privileges to create the schema, you will
    receive a message indicating that the GDOSYS schema could not be
    created.  If you do have sufficient privileges, the GDOSYS schema is
    created using the parameters you enter on the Create GDOSYS dialog
    box.

    All privileges on the objects in GDOSYS are granted to PUBLIC by
    default. You can change this and be more restrictive if you want.
     Read-only users require a minimum of the SELECT privilege on all
    objects in GDOSYS.  Users making edits to data need SELECT on all
    objects and SELECT, INSERT, and UPDATE on the GDOSYS.MODIFIEDTABLES
    and GDOSYS.MODIFICATIONLOG tables. Users who may need to create
    database objects, such as tables or views, will need to have SELECT,
    INSERT, UPDATE, and DELETE on all objects in GDOSYS.

    When the processing is complete, a message is displayed.

    If there are no changes to the GeoMedia metadata system, the
    following message is displayed:

    ![DBUtilitiesMessage1](0121380.png){#f660027
    .hgdalloutputslinkedgeomediatemplate height="161" width="421"
    vspace="0" hspace="0" align="bottom" border="0"}

    If there are changes to the GeoMedia metadata system, the following
    message is displayed:

    ![DBUtilitiesMessage2](0121381.png){#f660028
    .hgdalloutputslinkedgeomediatemplate height="161" width="384"
    vspace="0" hspace="0" align="bottom" border="0"}

To Update Existing GDOSYS Schema for Long Oracle Identifiers

Oracle added support for long identifiers in 12.2.  ****Create Metadata
Tables**** will create new metadata tables to be compatible with long
identifiers.  However, if you have an existing GDOSYS schema and wish to
use Oracle long identifiers you will need to manually update your GDOSYS
schema.  Oracle DBA's can use the *UpdateGDOSYSForLongIdentifiers.sql*
script in the *C:\\Program Files (x86)\\Common
Files\\Intergraph\\GeoMedia\\Scripts\\* folder to update the effected
GDOSYS metadata tables.  The script needs to be run from SQL\*Plus while
connected as a system DBA.

+--------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                       |
|                                                                                |
| [Overview of the Database Utilities](database_utilities.htm){target="_self"}   |
|                                                                                |
| [Using Database Utilities with                                                 |
| Access](using_database_utilities_with_access.htm){target="_self"}              |
|                                                                                |
| [Using Database Utilities with SQL Server (including SQL                       |
| Azure)](using_database_utilities_with_sql_server_azure.htm){target="_self"}    |
|                                                                                |
| [Using Database Utilities with SQL Server Spatial (including SQL               |
| Azure)](using_database_utilities_with_sql_server_no_azure.htm){target="_self"} |
|                                                                                |
| [Using Database Utilities with PostGIS](750010.htm){target="_self"}            |
|                                                                                |
| [Using Database Utilities with GeoPackage](892869.htm){target="_self"}         |
|                                                                                |
| [Database Connection Dialog                                                    |
| Box](database_connection_dialog_box.htm){target="_self"}                       |
|                                                                                |
| [Database Utilities Dialog                                                     |
| Box](database_utilities_dialog_box.htm){target="_self"}                        |
|                                                                                |
| [Create GDOSYS Schema (Metadata Tables) Dialog                                 |
| Box](create_gdosys_schema_metadata_tables_dialog_box.htm){target="_self"}      |
|                                                                                |
| [Insert Feature Class Metadata Dialog                                          |
| Box](insert_feature_class_metadata_dialog_box.htm){target="_self"}             |
|                                                                                |
| [Edit Feature Class Metadata](edit_feature_class_metadata.htm){target="_self"} |
|                                                                                |
| [Feature Class Properties Dialog                                               |
| Box](feature_class_properties_dialog_box.htm){target="_self"}                  |
|                                                                                |
| [General Tab](general_tab.htm){target="_self"}                                 |
|                                                                                |
| [Attributes Tab](attributes_tab.htm){target="_self"}                           |
|                                                                                |
| [Geometry Tab](geometry_tab.htm){target="_self"}                               |
|                                                                                |
| [Select Sequence Dialog Box](select_sequence_dialog_box.htm){target="_self"}   |
|                                                                                |
| [New Sequence Dialog Box](new_sequence_dialog_box.htm){target="_self"}         |
|                                                                                |
| [Delete Feature Class Metadata Dialog                                          |
| Box](delete_feature_class_metadata_dialog_box.htm){target="_self"}             |
|                                                                                |
| [Assign Coordinate System Dialog                                               |
| Box](assign_coordinate_system_dialog_box.htm){target="_self"}                  |
|                                                                                |
| [Select Coordinate System Dialog                                               |
| Box](select_coordinate_system_dialog_box.htm){target="_self"}                  |
|                                                                                |
| [Rename Coordinate System Dialog                                               |
| Box](edit_coordinate_system_dialog_box.htm){target="_self"}                    |
|                                                                                |
| [Create Modification Log Triggers Dialog                                       |
| Box](create_modification_log_triggers_dialog_box.htm){target="_self"}          |
|                                                                                |
| [Supporting Topics](121397.htm){target="_self"}                                |
|                                                                                |
| [About Hexagon](573725_2.htm){target="_self"}                                  |
+--------------------------------------------------------------------------------+
