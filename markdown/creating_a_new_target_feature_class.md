##### Creating a New Target Feature Class (Output to Database) {#t342873 .heading5}

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This topic applies only if your
output type is *Output to database*.

Suppose you want to create a new feature class in the target connection.
 You can create the feature class by copying an existing feature class
and by adding and/or deleting attributes.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When you create a table, it is
created immediately (not upon executing Schema Remodeler).

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \> \> Schema Remodeler** from **Start** menu.  The [Schema
    Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.
3.  Define a source connection to be used in the feature set.
4.  Define the target connection by selecting the **Target tab,** by
    selecting **Output to database**, and by setting the target
    connection.

### Procedure {#procedure .heading3}

1.  Select the **Feature Sets** tab of the **Schema Remodeler** dialog
    box.

    ![](o487864.png){#f487864 .hgdalloutputslinkedgeomediatemplate
    height="359" width="546" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Specify a new name for the **Feature Set Name** or keep the default
    name.

3.  Select the **Source Connection** by clicking in this cell for the
    feature set, and by selecting the appropriate connection from the
    list.

4.  Select the **Source Feature Class** by clicking in this cell for the
    feature set, and by selecting the appropriate source feature class
    name from the list.

5.  From the drop-down list in the **Target Feature Class** cell, select
    \<Show Like Features\>.

6.  Click the **Target Feature Class** cell again to see the drop-down
    list now shows only the target feature classes that are of the same
    type as the source feature class.

7.  Select \<Show All\> from the drop-down list in the **Target Feature
    Class** cell.

8.  Click the **Target Feature Class** cell again to see the drop-down
    list now shows all of the target feature classes that are contained
    in the target connection.

9.  From the drop-down list in the **Target Feature Class** cell, select
    \<Create Like\...\>.

    *The* [Create Table dialog
    box](create_table_dialog_box.htm "Create Table Dialog Box"){#h343010
    .jumptemplate target="_self"} is displayed.

10. Type the name of the new feature class in the **Table name** field.

11. If you want to narrow the listing of tables that is displayed in the
    **Create like** drop-down list (the option immediately below), you
    can use the **Filter** field to specify this text.

    Only those tables whose names contain the text that you specify in
    the **Filter** field are shown in the **Create like** drop-down
    list.

12. Select the table that is to be the template for your new target
    feature class from the **Create like** drop-down list.  This list
    displays the tables in both the source and target connections from
    which you can select a template.  

    The contents of this drop-down list can be limited if a filter has
    been defined (see the option immediately above).  Selecting a table
    from this list populates the **Field definitions** grid (see the
    option immediately below) with the field definitions of the table
    you selected.

13. In the **Field definitions** grid, define the attributes (fields)
    for the new target feature class.

    You can add new fields by entering a new field name on the blank row
    at the bottom of the grid. You can rename a field by selecting the
    **Field Name** cell in the grid and by typing a new name. You can
    alter the field type of an existing field by selecting a new type in
    the drop-down list under the **Field Type** column. You can also
    delete a field by clicking on the field?s **Field Name** cell and by
    pressing DELETE.

14. Click **OK** to add the new feature class.

15. [Save the
    changes](saving_changes_to_the_transformation_warehouse.htm "Saving Changes to the Transformation Warehouse"){#h343006
    .jumptemplate target="_self"} to the transformation warehouse.
