#### Defining a Source Connection {#t342869 .heading4}

You can define one or more source connections from which you will select
the source feature classes to map to target feature classes when you
create feature sets.  Source connections can be read-write or read-only.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
If your output type is *Output to database*: Once you have defined a
source connection and mapped at least one of its features to a target
feature by creating a feature set, you must not change either the source
or the target connection.  If a connection changes, you need to [import
a transformation
warehouse](importing_a_transformation_warehouse.htm "Importing a Transformation Warehouse (Output to Database)"){#h342963
.jumptemplate target="_self"} to redefine the mappings to use the new
location.

If you have a set of defined features sets within a .DWT and you delete
the source connection, you will also delete the feature sets built from
that source. A confirmation message appears to notify you about the
deletion and asks for confirmation that you want to continue.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If a source connection path is
invalid (for example, if the file no longer exists), that connection is
dimmed in the ****Source Connections**** grid, and is not enabled unless
the connection is restored.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \>** **\> Schema Remodeler** from **Start** menu.  The [Schema
    Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.

### Procedure {#procedure .heading3}

1.  Select the [Sources tab](sources_tab.htm "Sources Tab"){#h342994
    .jumptemplate target="_self"} of the ****Schema Remodeler**** dialog
    box.

    ![](o342989.png){#f342989 .hgdalloutputslinkedgeomediatemplate
    height="357" width="600" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Press the ****New**** button.

3.  On the ****New Connection**** dialog box that is displayed, create
    the connection to the database by selecting the ****Connection
    type****, a new ****Connection name**** if you want, and select
    ****Browse**** to locate the database file.

    ![](o342990.png){#f342990 .hgdalloutputslinkedgeomediatemplate
    height="159" width="291" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Click ****OK**** on the ****New Connection**** dialog box.
