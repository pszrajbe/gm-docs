##### Copying Attributes in GeoMedia Professional {#t131590 .heading5}

The creation of a spatial database not only includes capturing the map
data but also integrating the associated attribute information.  The
copy attribute function provides the tool for integration of spatial CAD
data with tabular attribute data where there is no common attribute key
field.  This copy attribute function is performed through a two-step
process of using the **[Copy Attributes
Definition](copying_attribute_definitions.htm "Copying Attribute Definitions in GeoMedia Professional"){#h131591
.jumptemplate target="_self"}** (GeoMedia Professional) and **Copy
Attributes** (GeoMedia Professional) commands, letting you link, then,
copy existing geometry and existing attributes.

Before you can copy attributes between features, you must establish the
source and the target feature classes, reference features, categories,
and queries, and which attribute fields will be copied from one to the
other.  You achieve this using the **Copy Attributes Definition**
command.  **Copy Attributes** performs the actual copy, that is, it
copies the row values of the selected attributes from a feature instance
of the source feature class to that of one or more feature instances of
the target feature class or query.  This command uses the required copy
information defined using the **Copy Attributes Definition** command.
 Only those values of attributes fields present in the copy definition
are copied.  Geometry fields are also available for selection.

When creating a new geometry field in the target feature class using
**Copy Attributes Definition** command:

- If the target feature class does not have an existing geometry field,
  then the new copied geometry field will be set as the primary geometry
  field and the coordinate system of the new geometry field will be set
  to the default coordinate system of the target warehouse.
- If the target feature class does have an existing geometry field, then
  the new copied geometry field will NOT be set as the primary geometry
  field and the coordinate system of the new geometry field will be set
  to match the coordinate system of the existing geometry field.

The following are two rules for selecting feature instances for a copy:

- A single feature instance from the source feature class must be
  selected from a data window or a map window.
- One or more feature instance(s) from the target feature class must be
  selected from a data window or a map window.

When you run the **Copy Attributes** command after making the required
select set, the features in the select set are validated with the copy
information and any mismatch that occurs during validation is displayed
to you.  Then, the row values of the selected attributes from the source
feature instance are copied to the feature instance(s) in the target
feature class.  No data conversion is performed by the **Copy
Attributes** command except from a smaller storage capacity numeric type
in the source feature class to a larger capacity numeric type in the
target feature class, or from a text type in the source feature class to
a larger capacity text or memo type in the target feature class.  

**Copy Attributes** does not allow the adding of new fields in the case
of a query's being selected as the target.

1.  Create a read-write connection to a GDO warehouse containing the
    target feature class to which attributes are to be copied.

2.  Create a read-write or read-only connection to the warehouse
    containing the source feature class, and select the attributes to be
    copied using the **Copy Attributes Definition** command.

3.  Select **Vector \> Attributes \> Copy \> Copy Attributes** to copy
    the attributes from the selected source feature to the target
    feature(s).

4.  Select the appropriate target feature class or query from a list of
    the available feature classes, queries, categories, and reference
    features from the **Target features** drop-down list.

5.  Select the appropriate source feature class or query from a list of
    the available feature classes, queries, categories, and reference
    features from the **Source features** drop-down list.

6.  Check the appropriate **Attribute to copy** check boxes; then click
    **OK**.

    If the selected attributes do not exist in the target feature class,
    the **New Attributes** dialog box is displayed to either create or
    not create field metadata in the target feature class.  

7.  Click **OK** to create metadata in the target feature
    class. Continue with Step 8.

    OR

    Click **Cancel** to redisplay the **Copy Attributes Definition**
    dialog box.

8.  Place one or more features from the target feature class and one
    feature from the source feature class into the select set.

9.  Select **Vector \> Attributes \> Copy \> Copy Attributes** to
    complete the copy.

10. *Optional:*  Select **Vector \> Attributes \> Copy \> Copy Attribute
    Definition** to redefine copy definition.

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
| [Copying Attribute Definitions in GeoMedia                                    |
| Professional](copying_attribute_definitions.htm){target="_self"}              |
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
