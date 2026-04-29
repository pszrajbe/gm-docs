#### Defining a Log File {#t342884 .heading4}

This tab lets you specify logging parameters.  A choice of a text log
file, and, if your output type is output to database, an Access table
can be selected to display any errors that may have occurred when Schema
Remodeler was executed.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \> \> Schema Remodeler** from **Start** menu.  The [Schema
    Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.

### Procedure {#procedure .heading3}

1.  Select the [Log tab](log_tab.htm "Log_Tab"){#h343077 .jumptemplate
    target="_self"} of the **Schema Remodeler** dialog box.

    ![](o343073.png){#f343073 .hgdalloutputslinkedgeomediatemplate
    height="297" width="500" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  With **Output to log file** checked, you can edit the name of the
    log file to be created when Schema Remodeler is executed.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the log file
    that you specify already exists, it will be overwritten the next
    time Schema Remodeler is executed. To retain the log file for each
    separate execution of Schema Remodeler, change the path to the log
    file or change the name of the log file each time you open the
    application.

3.  You can use **Browse** to locate an existing log file, and **View**
    to see the contents of an existing log file.

4.  Check **View log file** to indicate if the log file should be
    displayed automatically immediately after the execution of Schema
    Remodeler.  If checked, the log file is displayed.

5.  Check **Output failed features to \*\_ERROR table**  to indicate
    that data that does not correctly process during the transformations
    is saved to the \*\_ERROR table in the transformation warehouse (for
    example, *States_ERROR*).  You can view these features by using
    GeoMedia Professional.  **NOTE** This option is available only when
    the output type is **Output to database**.

6.  [Save the
    changes](saving_changes_to_the_transformation_warehouse.htm "Saving Changes to the Transformation Warehouse"){#h343006
    .jumptemplate target="_self"} to the transformation warehouse.
