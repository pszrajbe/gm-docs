##### Importing a Transformation Warehouse (Output to Database) {#t342871 .heading5}

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This topic applies only if your
output type is *Output to database*.

The [Import Transformation Warehouse
command](import_transformation_warehouse.htm "Import Transformation Warehouse"){#h343000
.jumptemplate target="_self"} lets you import a previously defined
transformation warehouse, called the *template*, reuse its mappings and
transformations, and output to a new .*dwt* file with the feature sets
remapped.  To do this, you use the ****Import Template Mappings****
dialog box to redefine the template\'s feature sets by remapping the
template\'s source feature classes to the new .*dw*t file\'s source
feature classes, and the template\'s target feature classes to the new
.*dwt* file\'s target feature classes.  By importing a transformation
warehouse, you can therefore \'reuse\' the defined feature sets by
remapping the source and target feature classes using different data
connections.  Once imported, these feature sets can be modified and
refined for the specific dataset. Any transformation warehouse whose
target type is *Output to database* can serve as a template.  This
command is not supported for transformation warehouses whose target type
is *Export to files*.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
The only supported transformation warehouse format is \*.*dwt*.  Older
formats are not supported.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \> \> Schema Remodeler** from **Start** menu.  The [Schema
    Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.

### Procedure {#procedure .heading3}

1.  Select ****File \> Import Transformation Warehouse****.

    ![](o342995.png){#f342995 .hgdalloutputslinkedgeomediatemplate
    height="298" width="400" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  On the ****Open Transformation Warehouse Template**** dialog box
    that is displayed, specify the name of the transformation warehouse
    (.*dwt* file) template that you want to import, and click
    ****Open****.

    ![](o342996.png){#f342996 .hgdalloutputslinkedgeomediatemplate
    height="298" width="400" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  On the ****New Transformation Warehouse**** dialog box that is
    displayed, specify the new name for the transformation warehouse
    that is to be created from the template, and click ****Save****.

    ![](o342997.png){#f342997 .hgdalloutputslinkedgeomediatemplate
    height="266" width="400" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  On the ****Import Template Mappings**** dialog box that is
    displayed, select the ****Source Mappings**** tab.  This tab lets
    you map the source connections from the template to the new source
    connections for your new .*dwt* file.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The ****Import
    Template Mappings**** dialog box does not display if there are no
    feature sets defined, or if there is no target connection defined in
    the template warehouse connection. A message appears that no
    mappings will be made, and the transformation warehouse is closed.

    The ****Source template connections**** field displays all of the
    *source* feature classes that were mapped in the template\'s feature
    sets, from their corresponding connections.

    The ****Source connections**** field displays all of the source
    connections that were defined in the template, which are all also
    available to you to use in your new .*dwt* file, if you want.
     However, if you do not want the data sources pointed to by these
    connections, you can remove them and also add new ones.

5.  To remove the source connections that you will not need for your new
    .*dwt* file, select the appropriate source connection, and then
    click ****Remove Connection****.

    *The connection is removed from the* ****Source connections****
    *field*.

6.  To add new source connections for your new .*dwt* file, click
    ****Add Connection****.

7.  Add the appropriate information in the ****New Connection**** dialog
    box that is displayed.

    *The new connection is added to the* ****Source connections****
    *field*.

8.  To create each new mapping one-by-one, select the template source
    feature class from the ****Source template connections**** field,
    the source feature class for your new .*dwt* file from the
    ****Source connections**** field, and click the ****Add**** button.

    *The new mapping is displayed in the* ****Source mappings****
    *field*.

    -OR-

    To create several mappings at once based on an exact match of any of
    the feature class names, select a connection from the ****Source
    template connections**** field, a connection from the ****Source
    connections**** field, and click ****Find Exact****.

    *The feature classes with matching names from the corresponding
    connections are displayed in the* ****Source mappings**** *field*.

9.  Select the ****Target Mapping**** tab to map the target feature
    classes from the template to the new target connection for your new
    .*dwt* file.

    ![](o342998.png){#f342998 .hgdalloutputslinkedgeomediatemplate
    height="266" width="400" vspace="0" hspace="0" align="bottom"
    border="0"}

    The ****Target template connection**** field displays all of the
    *target* feature classes that were mapped in the template\'s feature
    sets, from their connection.

    The ****Target connection**** field displays the target connection
    that was defined in the template, with all of the feature classes it
    contains.  You can define a new target connection by selecting
    ****Select Connection****.

10. If you want the target connection for your new .*dwt* file to be
    different from that of the template, click ****Select Connection****
    before defining any mappings.

11. Enter the appropriate information for the new target connection into
    the ****New Connection**** dialog box that is displayed.

    *The new connection is added to the* ****Target connection****
    *field, and the old one removed*.

12. To create each new target mapping one-by-one, select the template
    target feature class from the ****Target template connection****
    field, the target feature class for your new .*dwt* file from the
    ****Target connection**** field, and click the ****Add**** button.

    *The new mapping is displayed in the* ****Target mappings****
    *field*.

    -OR-

    To create several mappings at once based on similar names of the
    feature classes, select the connection from the ****Target template
    connection**** field, the connection from the ****Target
    connection**** field, and click ****Find Exact****.

    *The feature classes with matching names from the corresponding
    connections are displayed in the* ****Target mappings**** *field*.

13. When all of the source mappings that you want in your new .*dwt*
    file are displayed on the ****Source Mapping**** tab in the
    ****Source mappings**** field, and all of the new target mappings
    are displayed on the ****Target Mapping**** tab in the ****Target
    mappings**** field, click ****OK**** on the ****Import Template
    Mappings**** dialog box.

    The dialog box is dismissed.  When you select the ****Feature
    Sets**** tab, the feature classes that were displayed on the
    ****Import Template Mapping**** dialog box\'s ****Source
    Features**** column of the ****Source mappings**** field are now
    displayed in the ****Source Feature Class**** column of the
    ****Target output to database**** grid.  Correspondingly, the
    feature classes that were displayed on the ****Import Template
    Mapping**** dialog box\'s ****Target Features**** column of the
    ****Target mappings**** field are now displayed in the ****Target
    Feature Class**** column of the ****Target output to database****
    grid.  

    ![exclamation_point_icon](769380.png){#f769380_1
    .embeddedgiffiletemplate height="32" width="32" vspace="0"
    hspace="0" align="bottom" border="0"} Now that you have defined
    these new feature sets from the template\'s source and target
    feature classes, respectively, do not change the connection for
    these feature sets without rerunning ****Import Transformation
    Warehouse****.  Therefore, if the location of any of the source
    feature classes of the feature sets changes, or, if you want to
    change the target connection, you must rerun ****Import
    Transformation Warehouse**** to remap all of feature classes that
    are affected by this connection change.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The following
    validation occurs when you click ****OK**** on the ****Import
    Template Mappings**** dialog box:

    - The product first checks whether the source and target feature
      classes are properly mapped in the ****Source Mapping**** and
      ****Target Mapping**** tabs of the dialog box. If some feature
      sets are not mapped properly, a message appears that asks whether
      to delete the feature sets. If you click ****Yes****, the feature
      sets are deleted.
    - The feature sets are validated, and any transformations that are
      defined in the feature sets are validated.
    - The attribute mappings are checked to see whether the source and
      target attributes are present in the respective connections. If
      they are not present, the attribute mapping is deleted and a
      corresponding message is displayed. Finally, the new
      transformation warehouse with updated feature sets, attribute
      mappings and connections is opened.

    ![exclamation_point_icon](769380.png){#f769380_2
    .embeddedgiffiletemplate height="32" width="32" vspace="0"
    hspace="0" align="bottom" border="0"} If you click ****Cancel**** on
    the ****Import Template Mapping**** dialog box, the transformation
    warehouse closes. The new transformation warehouse that you have
    specified is created, but it is empty.
