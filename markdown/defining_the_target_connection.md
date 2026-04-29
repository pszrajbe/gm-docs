##### Defining the Target Connection (Output to Database) {#t342872 .heading5}

If your output type is *output to database*, the target connection is
the connection from which you will select the target feature classes to
which you will map the source feature classes when you create feature
sets.  The target connection can only be read-write.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}

- Once you have defined the target connection and mapped at least one of
  its target features from a source feature by creating a feature set,
  you should not change the location (path) of the target connection.
   If this path does change, you need to [import a transformation
  warehouse](importing_a_transformation_warehouse.htm "Importing a Transformation Warehouse (Output to Database)"){#h342963
  .jumptemplate target="_self"} to redefine the mappings to use the new
  location.
- If your target is an SQL Server database and the tables already exist
  in that database, you must first turn off autoincrement (set the
  Identity flag to No) for any columns in those existing tables.
   Otherwise, the data will not map correctly for those tables.  After
  the data is mapped successfully upon executing Schema Remodeler, you
  can turn autoincrement back on (set the Identify flag to Yes) for the
  applicable columns.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \> Utilities \> Schema Remodeler**.  The [Schema Remodeler
    dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.

### Procedure {#procedure .heading3}

1.  Select the **Target tab** of the **Schema Remodeler** dialog box.

    ![](o343001.png){#f343001 .hgdalloutputslinkedgeomediatemplate
    height="297" width="500" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Select **Output to database**.

3.  Click **New Connection**.

    *The* **New Connection** *dialog box is displayed, showing only
    read-write connections.*

4.  *O*n the **New Connection** dialog box, create the connection to the
    database by selecting the **Connection type**, a new **Connection
    name** if you want, and select **Browse** to locate the database
    file.

    ![](o342990.png){#f342990 .hgdalloutputslinkedgeomediatemplate
    height="159" width="291" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Click **OK** on the **New Connection** dialog box.

    *The connection is created.  The connection name is displayed in
    the* **Connection** *field, the type is displayed in the* **Type**
    *field, and the path to the warehouse is displayed in the*
    **Warehouse** *field*.

    ![](o343002.png){#f343002 .hgdalloutputslinkedgeomediatemplate
    height="297" width="500" vspace="0" hspace="0" align="bottom"
    border="0"}

6.  In the **Commit interval** field, specify the number of records
    (GeoMedia recordsets) to transform and commit at one time.  The
    default is 500.  If the commit fails on any batch of records, the
    previously written records are retained but the current batch is
    rolled back and errors are logged in the log file.

7.  Check the **Clear all existing records in target tables** check box
    to delete any existing records in the target table before
    transforming the source data.  When more than one feature set is
    mapped to the same target table, any records that already exist in
    the target table are deleted during processing, and are replaced by
    the records of the first feature set; the records from the remaining
    feature sets are appended.  Leaving the box unchecked causes the
    newly transformed records to be appended to the existing table\'s
    records if duplicate records do not exist.

    Click
    [here](374590.htm "Defining the Target Connection (Output to Database) Example Workflow"){#h374592
    .jumptemplate target="_self"} to see example workflows.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you have a large
    number of records in an SQL Server or an Access database, it may be
    preferable for performance reasons to clear the records directly
    from the database before executing Schema Remodeler.

8.  [Save the
    changes](saving_changes_to_the_transformation_warehouse.htm "Saving Changes to the Transformation Warehouse"){#h343006
    .jumptemplate target="_self"} to the transformation warehouse.
