##### Copying Attribute Definitions in GeoMedia Professional {#t131588 .heading5}

The creation of a spatial database not only includes capturing the map
data but also integrating the associated attribute information.  The
copy attribute function provides the tool for integration of spatial CAD
data with tabular attribute data.  This copy attribute function is
performed through a two-step process of using the **Copy Attributes**
**Definition** (GeoMedia Professional) and **[Copy
Attributes](copying_attributes.htm "Copying Attributes in GeoMedia Professional"){#h131589
.jumptemplate target="_self"}** (GeoMedia Professional) commands,
letting you link existing geometry and existing attributes.

**Copy Attributes Definition** lets you select a source feature from
read-only or read-write connections, reference features, queries, or
categories, from which attributes will be copied to the **target**
feature class.  This information is then used by the **Copy Attributes**
command to perform the copy.

1.  Create a read-write connection to a GDO warehouse containing the
    target feature class to which attributes are to be copied.

2.  Create a read-write or read-only connection to the warehouse
    containing the source feature from which attribute fields are to be
    copied.

3.  Select **Vector \> Attributes \> Copy \> Copy Attribute
    Definition**.

4.  On the **[Copy Attributes
    Definition](copy_attributes_definition_dialog_box.htm "Copy Attributes Definition Dialog Box"){#h131592
    .jumptemplate target="_self"}** [dialog
    box](copy_attributes_definition_dialog_box.htm "Copy Attributes Definition Dialog Box"){#h131592_2
    .jumptemplate target="_self"}, select the appropriate feature class,
    reference feature, category, or query from the **Target features**
    drop-down list.

5.  Select the appropriate feature class, reference feature, category,
    or query from the **Source features** drop-down list.

6.  Check the appropriate **Attribute to copy** check boxes; then click
    **OK**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}To select/unselect
    all attributes, click **Select All** or **Unselect All**.

    If the selected attributes do not exist in the target feature class,
    the **New Attributes** dialog box is displayed to create or not to
    create field metadata in the target feature class.

7.  Click **OK** to create metadata in the target feature class.
     Continue with Step 8.

    OR

    Click **Cancel** to redisplay the **Copy Attributes Definition**
    dialog box.

8.  Place one or more features from the target feature class and one
    feature from the source feature class into the select set.

9.  Click the **[Copy
    Attributes](copying_attributes.htm "Copying Attributes in GeoMedia Professional"){#h131589_2
    .jumptemplate target="_self"}** command button to complete the copy.

10. Click the **Copy Attributes Definition** command button (or menu
    item) to redefine copy definition.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You cannot create new columns for
a feature class in an Oracle Object Model read-write warehouse
connection.

+-------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                      |
|                                                                               |
| [Editing Feature Geometry](131580.htm){target="_self"}                        |
|                                                                               |
| [Using Construction Aids in GeoMedia Professional and GeoMedia                |
| Advantage](using_construction_aids.htm){target="_self"}                       |
|                                                                               |
| [Changing a Feature Class in GeoMedia                                         |
| Professional](changing_a_feature_class.htm){target="_self"}                   |
|                                                                               |
| [Adding and Continuing Feature Geometry in GeoMedia                           |
| Professional](adding_and_continuing_feature_gmp.htm){target="_self"}          |
|                                                                               |
| [Updating Attributes in GeoMedia Professional and GeoMedia                    |
| Advantage](updating_attributes.htm){target="_self"}                           |
|                                                                               |
| [Updating Attributes Using Text in GeoMedia                                   |
| Professional](updating_attributes_using_text.htm){target="_self"}             |
|                                                                               |
| [Copying Attributes in GeoMedia                                               |
| Professional](copying_attributes.htm){target="_self"}                         |
|                                                                               |
| [Working with Feature, Image, and Select Set                                  |
| Properties](editing_and_reviewing_feature_im.htm){target="_self"}             |
|                                                                               |
| [Editing Feature Geometry](editing_feature_geometry_gmp.htm){target="_self"}  |
|                                                                               |
| [Generating Base Geometry](generating_base_geometry.htm){target="_self"}      |
|                                                                               |
| [Simplifying Geometry in GeoMedia Professional and GeoMedia                   |
| Advantage](216232.htm){target="_self"}                                        |
|                                                                               |
| [Smoothing Geometry in GeoMedia Professional and GeoMedia                     |
| Advantage](216263.htm){target="_self"}                                        |
|                                                                               |
| [Moving Feature Geometry, Images, or Labels in GeoMedia Professional and      |
| GeoMedia Advantage](moving_feature_geometry_images_o.htm){target="_self"}     |
|                                                                               |
| [Deleting Feature                                                             |
| Geometry](deleting_feature_geometry_gmp.htm){target="_self"}                  |
|                                                                               |
| [Partially Deleting a Linear Feature in GeoMedia                              |
| Professional](partially_deleting_a_linear_feature.htm){target="_self"}        |
|                                                                               |
| [Splitting Features in GeoMedia Professional and GeoMedia                     |
| Advantage](splitting_features.htm){target="_self"}                            |
|                                                                               |
| [Merging Features in GeoMedia Professional and GeoMedia                       |
| Advantage](merging_features.htm){target="_self"}                              |
|                                                                               |
| [Copying Features in GeoMedia Professional and GeoMedia                       |
| Advantage](copying_features.htm){target="_self"}                              |
|                                                                               |
| [Copying a Feature Parallel in GeoMedia                                       |
| Professional](copying_a_feature_parallel.htm){target="_self"}                 |
|                                                                               |
| [Spinning Geometry](spinning_geometry_gmp.htm){target="_self"}                |
|                                                                               |
| [Trimming Linear Features in GeoMedia                                         |
| Professional](trimming_linear_features_dynamic.htm){target="_self"}           |
|                                                                               |
| [Trimming a Linear Feature to Intersection in GeoMedia                        |
| Professional](trimming_a_linear_feature.htm){target="_self"}                  |
|                                                                               |
| [Extending a Linear Feature in GeoMedia                                       |
| Professional](extending_a_linear_feature_dynamic.htm){target="_self"}         |
|                                                                               |
| [Extending a Linear Feature to an Intersection in GeoMedia                    |
| Professional](extending_a_linear_feature.htm){target="_self"}                 |
|                                                                               |
| [Extending Two Lines to Intersection in GeoMedia                              |
| Professional](extending_two_lines_to_intersection.htm){target="_self"}        |
|                                                                               |
| [Constructing a Circular Fillet in GeoMedia                                   |
| Professional](constructing_a_circular_fillet.htm){target="_self"}             |
|                                                                               |
| [Rotating Features in GeoMedia                                                |
| Professional](rotating_features_in_geomedia_professional.htm){target="_self"} |
|                                                                               |
| [Reversing Direction in GeoMedia                                              |
| Professional](reversing_direction.htm){target="_self"}                        |
|                                                                               |
| [Redigitizing Geometry in GeoMedia Professional and GeoMedia                  |
| Advantage](redigitizing_geometry.htm){target="_self"}                         |
|                                                                               |
| [Inserting an Intersection in GeoMedia                                        |
| Professional](inserting_an_intersection.htm){target="_self"}                  |
|                                                                               |
| [Deleting Features](deleting_features_gmp.htm){target="_self"}                |
|                                                                               |
| [Undoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](undoing_placement_and_editing_mo_1.htm){target="_self"}   |
|                                                                               |
| [Redoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](redoing_placement_and_editing_mo.htm){target="_self"}     |
|                                                                               |
| [Setting the Default Height in GeoMedia                                       |
| Professional](setting_the_default_height.htm){target="_self"}                 |
+-------------------------------------------------------------------------------+
