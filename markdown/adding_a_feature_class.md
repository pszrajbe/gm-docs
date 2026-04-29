#### Adding a Feature Class {#t131538 .heading4}

1.  Activate a [map
    window](javascript:toggleInline('130837') "map window"){#h130837
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837 .expandinginline
    style="display:none"} or a [data
    window](javascript:toggleInline('130868') "data window"){#h130868
    .expandinginlinetemplate target="_self"}[ A formatted view of the
    nongraphic attributes of features, divided vertically by columns and
    horizontally by rows.]{#d130868 .expandinginline
    style="display:none"} .

2.  Select **Manage Data \> Feature Data \> Features** to open the
    [Feature Class
    Definition](feature_class_definition_dialog_.htm "Feature Class Definition Dialog Box"){#h131539
    .jumptemplate target="_self"} dialog box.

3.  From the **Feature** tree, select the
    [warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
    .expandinginlinetemplate target="_self"}[ Source of geographic data
    for the software.]{#d130799 .expandinginline style="display:none"}
    [connection](javascript:toggleInline('130801') "connection"){#h130801
    .expandinginlinetemplate target="_self"}[ The link between a
    GeoWorkspace and a warehouse.]{#d130801 .expandinginline
    style="display:none"} in which you want to create a [feature
    class](javascript:toggleInline('130930') "feature class"){#h130930
    .expandinginlinetemplate target="_self"}[ The classification to
    which each instance of a feature is assigned. For example, a data
    set generally consists of several feature classes, such as roads,
    bridges, schools, and churches.]{#d130930 .expandinginline
    style="display:none"} .

4.  Click **New**.

5.  On the **General** tab of the
    [Properties](properties_dialog_box.htm "Properties Dialog Box"){#h131215
    .jumptemplate target="_self"} dialog box, type a name for the
    feature class.  The feature class name must be unique within a
    warehouse.

6.  Optional:  Type a description of the feature class.

7.  From the **Geometry Type** drop-down list, select a
    [geometry](javascript:toggleInline('130938') "geometry"){#h130938
    .expandinginlinetemplate target="_self"}[ The graphic representation
    of a feature in the map window. Features are represented by five
    geometry types: area, linear, point, compound, and graphics
    (labels).]{#d130938 .expandinginline style="display:none"} type for
    the feature class.  (To create a feature class for labels or for
    inserting text, select a geometry type of **Text**.)

8.  For a feature class other than a nongraphic type (None):

    To change the default coordinate system, select a coordinate system
    from the **Coordinate System** drop-down list; then click **Set as
    Default**.

    OR

    To change the coordinate system, select a different coordinate
    system from the **Coordinate System** drop-down list.

    OR

    To review and/or edit the coordinate system properties, click
    **Properties**; then make the appropriate changes on the
    **Coordinate System** dialog box.

    Note that you can only edit the definition of a coordinate system
    that has not yet been written to the warehouse.  Otherwise, the
    **Coordinate System** dialog box is in read-only mode.

    OR

    To define a new coordinate system and assign it to the feature
    class, click **New**; then define the coordinate system on the
    [Coordinate
    Systems](geoworkspace_coordinate_system_d.htm "GeoWorkspace Coordinate System Dialog Box"){#h130808
    .jumptemplate target="_self"} dialog box.

9.  Click the **Attributes** tab, which contains a grid with a row for
    each attribute definition.

10. To define a unique primary key for the feature class, click a cell
    in the **Key** column or select the row then click on the **Set
    Primary Key** button or press the space bar.  You can define
    multiple rows as key columns.

11. In the **Name** column, type attribute names.  Each of these must be
    unique for the feature class.

12. Click the cell in **Type** for each row to display the drop-down
    list of available data types.

13. Select a data type, and define its parameters at the bottom of the
    **Attributes** tab, which varies with the data type selected.  The
    **AutoNumber** data type has no parameters for you to define.

14. Optional:  Type a brief description of the attribute in the
    **Description** cell of each attribute.

15. Click **OK**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- This command is available only when a map or data window is active and
  a
  [read-write](javascript:toggleInline('130932') "read-write"){#h130932
  .expandinginlinetemplate target="_self"}[ A warehouse connection that
  allows you to view, analyze, and change the data.]{#d130932
  .expandinginline style="display:none"} warehouse connection is open.

- Using this command clears an existing select set.

- When editing or creating attribute names, the fields in the **Name**
  column may seem to become un-editable.  If this occurs, toggle the
  **Hypertext** check box on then off.  The field should be editable
  again.

  The words in the following list are the keywords in SQLParser.  They
  are considered GeoMedia Keywords.  As such, they cannot be used in
  table or column names or anywhere else in a given warehouse.  They can
  only be used as part of SQL queries.

  ABS, ALL, AND, ANY, ASC, AVG, BETWEEN, BY, COMMIT, COUNT, DATE,
  DELETE, DESC, DISTINCT, EXISTS, FLOAT, FROM, GROUP, HAVING, ININSERT,
  INTO, IS, LIKE, MAX, MIN, NOT, NULL, ON, OR, ORDER, ROLLBACK, SELECT,
  SET, SOME, SUM, TIME, TIMESTAMP, UNION, UPDATE, VALUES, WHERE, WITH,
  TO_DATE, TO_CHAR, TO_NUMBER

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
Once a dataset is converted to AFM, creating feature classes in non-AFM
mode is not supported for connections to databases that do not support
triggers (like Access) or for database instances that do not have
triggers enabled.

If connected in non-AFM mode to a database instance that has AFM
metadata but no AFM database triggers installed, then the AFM portion of
the metadata is not created for feature classes when using Feature Class
Definition command, etc. This can be rectified by running the Feature
Model command and adding feature classes (and attribute classes).

+----------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                         |
|                                                                                  |
| [Working with Feature Classes](working_with_feature_classes.htm){target="_self"} |
|                                                                                  |
| [Working with Feature                                                            |
| Classes](working_with_feature_classes_gmp.htm){target="_self"}                   |
|                                                                                  |
| [Displaying the Names of Feature Classes in a                                    |
| Warehouse](displaying_the_names_of_feature_.htm){target="_self"}                 |
|                                                                                  |
| [Reviewing a Feature Class](reviewing_a_feature_class.htm){target="_self"}       |
|                                                                                  |
| [Editing a Feature Class](editing_a_feature_class.htm){target="_self"}           |
|                                                                                  |
| [Copying a Feature Class](copying_a_feature_class.htm){target="_self"}           |
|                                                                                  |
| [Deleting a Feature Class](deleting_a_feature_class.htm){target="_self"}         |
|                                                                                  |
| [Geocoding Coordinates](geocoding_coordinates.htm){target="_self"}               |
|                                                                                  |
| [Working with the Coordinate System For a Feature                                |
| Class](reviewing_or_modifying_the_default_coordinate_system.htm){target="_self"} |
|                                                                                  |
| [Attaching an External Data Source](131559.htm){target="_self"}                  |
|                                                                                  |
| [Inserting Feature Geometry](131565.htm){target="_self"}                         |
|                                                                                  |
| [Editing Feature Geometry](131580.htm){target="_self"}                           |
|                                                                                  |
| [Setting SmartSnaps in GeoMedia Professional and GeoMedia                        |
| Advantage](131652.htm){target="_self"}                                           |
|                                                                                  |
| [Measuring](131655.htm){target="_self"}                                          |
+----------------------------------------------------------------------------------+
