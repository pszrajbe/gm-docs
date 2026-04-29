#### Working with the Coordinate System For a Feature Class {#t131558 .heading4}

For a new feature class being defined or an existing feature class being
edited (other than non-geographic) that has no data, you can define or
review the coordinate system properties of the default coordinate
system.

1.  Select **Manage Data \> Feature Data \> Features**.

2.  Click **New** or **Edit** on the **[Feature Class
    Definition](feature_class_definition_dialog_.htm "Feature Class Definition Dialog Box"){#h131539
    .jumptemplate target="_self"}** dialog box to open the
    **[Properties](properties_dialog_box.htm "Properties Dialog Box"){#h131215
    .jumptemplate target="_self"}** dialog box.

3.  Click **Properties** on the **General tab of the Properties dialog
    box**.

4.  On the **General** tab of the **[Coordinate
    System](geoworkspace_coordinate_system_d.htm "GeoWorkspace Coordinate System Dialog Box"){#h130808
    .jumptemplate target="_self"}** dialog box, review or modify the
    feature class coordinate system.

5.  *Optional*:  To change the storage units and storage center, select
    the **Storage Space** tab.

6.  For projected coordinate systems only:  On the **Projection Space**
    tab, select a projection algorithm from the **Projection algorithm**
    drop-down list.

    To change parameters, click **Projection Parameters**.  Depending on
    the projection algorithm selected, some text boxes may be read-only.

7.  *Optional:*  On the **Geographic Space** tab, select the geodetic
    datum from the **Geodetic datum** drop-down list.

8.  *Optional:*  If you select a user-defined (non-standard) geodetic
    datum, you can change the ellipsoid on the **Geographic Space** tab;
    and if you select a user-defined (non-standard) ellipsoid, you can
    change ellipsoid parameters as well.

9.  *Optional:*  Give the coordinate system a **Name** and a
    **Description**. Both will be stored in the warehouse and can make
    it easier to determine what coordinate systems are assigned to
    specific feature classes.  To create a default coordinate system for
    the warehouse, enter *Default* in the **Description** field.  You
    should only assign one default coordinate system per warehouse.

10. Click **OK** to save the coordinate system changes.

11. Click **OK** on the **Properties** dialog box to update the primary
    geometry field with the modified coordinate system information.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Working with Feature                                                 |
| Classes](working_with_feature_classes.htm){target="_self"}            |
|                                                                       |
| [Working with Feature                                                 |
| Classes](working_with_feature_classes_gmp.htm){target="_self"}        |
|                                                                       |
| [Displaying the Names of Feature Classes in a                         |
| Warehouse](displaying_the_names_of_feature_.htm){target="_self"}      |
|                                                                       |
| [Adding a Feature Class](adding_a_feature_class.htm){target="_self"}  |
|                                                                       |
| [Reviewing a Feature                                                  |
| Class](reviewing_a_feature_class.htm){target="_self"}                 |
|                                                                       |
| [Editing a Feature                                                    |
| Class](editing_a_feature_class.htm){target="_self"}                   |
|                                                                       |
| [Copying a Feature                                                    |
| Class](copying_a_feature_class.htm){target="_self"}                   |
|                                                                       |
| [Deleting a Feature                                                   |
| Class](deleting_a_feature_class.htm){target="_self"}                  |
|                                                                       |
| [Geocoding Coordinates](geocoding_coordinates.htm){target="_self"}    |
|                                                                       |
| [Attaching an External Data Source](131559.htm){target="_self"}       |
|                                                                       |
| [Inserting Feature Geometry](131565.htm){target="_self"}              |
|                                                                       |
| [Editing Feature Geometry](131580.htm){target="_self"}                |
|                                                                       |
| [Setting SmartSnaps in GeoMedia Professional and GeoMedia             |
| Advantage](131652.htm){target="_self"}                                |
|                                                                       |
| [Measuring](131655.htm){target="_self"}                               |
+-----------------------------------------------------------------------+
