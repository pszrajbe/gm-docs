#### Using Schema Remodeler {#t342866 .heading4}

There are many ways of using Schema Remodeler, depending on how you want
the utility to output your data.  For example, you may just want to
output your data from one warehouse to another, and so you would need to
create feature sets which map the *source* feature classes to the
*target* feature classes.  Alternatively, you can export the data to
files rather than to a database.  In addition, you may want to perform
one or more transformations, in any order, on your data before it is
output to the target database or exported to a file. You can define an
area filter to filter your data globally, or you can do this for only a
portion of your data by applying a spatial filter transformation.

Then, when you have all of your settings defined, you can execute the
utility either by using the ****Execute**** button, or from the command
line.

See the [Minimum Requirements for Executing Schema
Remodeler](minimum_requirements_for_running_schema_remodeler.htm "Minimum Requirements for Executing Schema Remodeler"){#h342961
.jumptemplate target="_self"} to see what you need to have defined, as a
minimum, before you can execute this utility.

### General Workflow for Outputting to a Database {#general-workflow-for-outputting-to-a-database .heading3}

1.  Start Schema Remodeler, by selecting **GeoMedia Desktop 2023 \> \>
    Schema Remodeler** from **Start** menu.

    OR

    Double click on a transformation warehouse (*.dwt* file).

2.  [Create a new transformation warehouse, open an existing
    transformation
    warehouse](creating_or_opening_a_transformation_warehouse.htm "Creating or Opening a Transformation Warehouse"){#h342962
    .jumptemplate target="_self"}, or import a transformation warehouse.
     You would [import a transformation
    warehouse](importing_a_transformation_warehouse.htm "Importing a Transformation Warehouse (Output to Database)"){#h342963
    .jumptemplate target="_self"} if you want to reuse its contents  in
    a new transformation warehouse, or if you want to change the
    connection of a source or target warehouse.

3.  If you want to [apply a spatial area filter
    globally](defining_an_area_filter.htm "Defining an Area Filter"){#h342964
    .jumptemplate target="_self"} to all data that is to be transformed,
    select the [Area Filter
    tab](area_filter_tab.htm "Area Filter Tab"){#h342965 .jumptemplate
    target="_self"} of the ****Schema Remodeler**** dialog box.

4.  [Define one or more source
    connections.](defining_a_source_connection.htm "Defining a Source Connection"){#h342966
    .jumptemplate target="_self"}  Source connections can be read-only
    or read-write.

5.  [Define the target
    connection](defining_the_target_connection.htm "Defining the Target Connection (Output to Database)"){#h342967
    .jumptemplate target="_self"} by first selecting ****Output to
    database**** on the ****Target**** tab.  Note that the target
    connection must be read-write.

6.  [Define one or more feature
    sets](defining_a_feature_set_(output_to_database).htm "Defining a Feature Set (Output to Database)"){#h342968
    .jumptemplate target="_self"}, and [perform attribute
    mapping](mapping_attributes_(output_to_database).htm "Mapping Attributes (Output to Database)"){#h342969
    .jumptemplate target="_self"}.  Optionally, [select one or more
    transformations](defining_transformations.htm "Defining Transformations"){#h342970
    .jumptemplate target="_self"}.  There are additional steps to take
    in attribute mapping if you are mapping attributes that contain
    [picklist](mapping_a_picklist.htm "Mapping a Picklist"){#h342971
    .jumptemplate target="_self"} values.

7.  [Select a log
    file](defining_a_log_file.htm "Defining a Log File"){#h342972
    .jumptemplate target="_self"} if you want.

8.  Execute Schema Remodeler, either by selecting the [Execute
    button](executing_schema_remodeler_from_dialog_box.htm "Executing Schema Remodeler from the Dialog Box"){#h342973
    .jumptemplate target="_self"} on the [Schema Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"}, or from the [command
    line](executing_schema_remodeler_from_the_command_line.htm "Executing Schema Remodeler from the Command Line"){#h342975
    .jumptemplate target="_self"}.

### General Workflow for Exporting to a File {#general-workflow-for-exporting-to-a-file .heading3}

1.  Start Schema Remodeler, by selecting **GeoMedia Desktop 2023 \> \>
    Schema Remodeler**.

    OR

    Double click on a transformation warehouse (*.dwt* file).

2.  [Create a new transformation warehouse or open an existing
    transformation
    warehouse](creating_or_opening_a_transformation_warehouse.htm "Creating or Opening a Transformation Warehouse"){#h342962_2
    .jumptemplate target="_self"}.

3.  If you want to [apply a spatial area filter
    globally](defining_an_area_filter.htm "Defining an Area Filter"){#h342964_2
    .jumptemplate target="_self"} to all data that is to be transformed,
    select the [Area Filter
    tab](area_filter_tab.htm "Area Filter Tab"){#h342965_2 .jumptemplate
    target="_self"} of the ****Schema Remodeler**** dialog box.

4.  [Define one or more source
    connections.](defining_a_source_connection.htm "Defining a Source Connection"){#h342966_2
    .jumptemplate target="_self"}  Source connections can be read-only
    or read-write.

5.  [Define the file that you want to use for exporting the
    data](defining_the_target_files_(export_to_file).htm "Defining the Target File (Export to File)"){#h342976
    .jumptemplate target="_self"}, and the corresponding information for
    that file, using the ****Target**** tab.

6.  [Define one or more
    tileset(s)](defining_a_tileset.htm "Defining a Tileset (Export to File)"){#h342977
    .jumptemplate target="_self"} by selecting feature classes from the
    source connection that can be used to clip your data into distinct
    files.

7.  [Define one or more feature
    sets.](defining_a_feature_set_(export_to_file).htm "Defining a Feature Set (Export to File)"){#h342978
    .jumptemplate target="_self"}  Set the [Export
    parameters](defining_export_parameters.htm "Defining Export Parameters (Export to File)"){#h342979
    .jumptemplate target="_self"}, and [perform attribute
    mapping](mapping_attributes_(export_to_file).htm "Mapping Attributes (Export to File)"){#h342980
    .jumptemplate target="_self"}.  Optionally, [select one or more
    transformations](defining_transformations.htm "Defining Transformations"){#h342970_2
    .jumptemplate target="_self"}.

8.  [Select a log
    file](defining_a_log_file.htm "Defining a Log File"){#h342972_2
    .jumptemplate target="_self"} if you want.

9.  Execute Schema Remodeler, either by selecting the [Execute
    button](executing_schema_remodeler_from_dialog_box.htm "Executing Schema Remodeler from the Dialog Box"){#h342973_2
    .jumptemplate target="_self"} on the [Schema Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974_2
    .jumptemplate target="_self"}, or from the [command
    line](executing_schema_remodeler_from_the_command_line.htm "Executing Schema Remodeler from the Command Line"){#h342975_2
    .jumptemplate target="_self"}.
