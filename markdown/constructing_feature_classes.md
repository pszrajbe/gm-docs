##### Constructing Feature Classes {#t341734 .heading5}

Use this procedure to create a selected schema\'s feature classes into a
target connection.  By default all the feature classes are set to the
default coordinate system of in the target connection.  You will have
the option to select the coordinate system for each feature class
definition.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
 When constructing a feature class that has a PickList defined and when
your target connection is Oracle or SQLServer, be sure the GeoMedia
picklist table specified in GAliasTable by TableType INGRPickLists has a
primary key.  This primary key should be composed of the FeatureName and
FieldName columns.  If the picklist table does not have a primary key,
you will receive the error, \"Inserts are not allowed on a relation that
does not have a Primary Key,\" and the Picklist for the new feature
class will not be associated.  If you have duplicate entries in the
PickList table, you may not be able to assign a primary key.   You will
need to remove the duplicate entries before you can set the key columns.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Within GeoMedia Professional, select **Manage Data \> Schemas \>
    Schema Manager**.

    *The* **Schema Manager** *dialog box displays*.

2.  There must be a defined schema that contains at least one Feature
    Class.

### Procedure {#procedure .heading3}

1.  On the **Schema Manager** dialog box, select the schema containing
    the feature classes you want to construct in the target schema.

2.  Click **Construct Feature Classes\...**

    ![](o342266.png){#f342266 .hgdalloutputslinkedgeomediatemplate
    height="425" width="524" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  If you have more than one GeoMedia connection, use the drop-down
    arrow in the **Target connection** field to select the connection
    where you want to construct the feature classes.

4.  By default, all the feature class definitions are selected for
    output.  Click **Active** to turn off individual feature classes.

    OR

    Click **Unselect All** to unselect all the feature classes, and then
    select the ones you want to output.

5.  By default all the feature classes are set to the default coordinate
    system of the target connection.  To set an individual feature class
    to another coordinate system, click in the **Coordinate System**
    field and click on the drop-down arrow to review the available
    coordinate systems and select one for the feature class.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can select more
    than one row of the grid by holding down the SHIFT or CTRL keys.

6.  If you make changes to the coordinate system fields and then want to
    return them to the default coordinate system, select them and click
    **Set to Default**.

    *Only the selected feature class entries will be reset to the
    default coordinate system*.

7.  If you want to reset the default coordinate system, click **Reset
    Default**.

    ![](o342267.png){#f342267 .hgdalloutputslinkedgeomediatemplate
    height="266" width="349" vspace="0" hspace="0" align="bottom"
    border="0"}

8.  In the **Default Coordinate System** dialog box that displays, you
    have the option of specifying a new coordinate system, reviewing the
    coordinate systems available in the target connection, or selecting
    a coordinate system and setting it as the default.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} For more
    information on defining a new coordinate system, see the **Defining
    a Coordinate System for a GeoWorkspace** topic in Geomedia Help.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Making changes to
    the default coordinate system does not change the coordinate system
    entry for the feature classes.

9.  After you select the feature classes you want to output, and verify
    the coordinate system is set correctly, click **OK**.

    *The feature classes and the related metadata of the selected schema
    are created in the target connection, the* **Construct Feature
    Classes** *dialog box is dismissed, and the* **Schema Manager**
    *dialog box redisplays.  If a feature class definition already
    exists in the target connection then the* **Duplicate Feature
    Class** *dialog box is displayed asking you either to rename, to
    replace the existing or to skip the feature class definition. A
    progress bar is displayed at the bottom of GeoMedia Professional to
    indicate the progress of each feature class being created. All the
    Picklists are populated into a single table named GSMPickListTable
    with three columns - value, description and PickListName columns.*
