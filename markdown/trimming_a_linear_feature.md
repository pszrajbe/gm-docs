##### Trimming a Linear Feature to Intersection in GeoMedia Professional {#t131636 .heading5}

Use **Trim to Intersection** (GeoMedia Professional) to trim an
overlapping linear feature in a read-write warehouse. The selected
feature will be trimmed to the closest intersection from the end point
closest to the cursor. The intersecting feature can be another linear
feature or an area boundary.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When digitizing or editing data in
GeoMedia Professional, you must ensure that the GeoWorkspace coordinate
system matches the coordinate system of the feature class being edited
or digitized.  Failure to do so can result in data that contains
incorrect coordinates.  GeoMedia Professional will compare the workspace
coordinate system to the coordinate system of the feature you select for
editing and will warn you if there is a mismatch (it will be up to you
to rectify the mismatch).

1.  Create a connection to a read-write warehouse, and display features
    in the map window.

2.  Select **Vector \> Geometry \> Trim and Extend \> Trim \> Trim to
    Intersection.**

    The select set is cleared of any features.

3.  Move the cursor over the features in the map window to highlight the
    portion of a linear feature to be trimmed.

4.  Click the highlighted feature to delete the trimmed portion and to
    update the modified geometry in the warehouse.

    If the **Maintain coincidence** option on the **[Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** tab of the **Options** dialog box is
    selected, a vertex is added to all features that are coincident at
    the point to which the feature was trimmed.

    If the **Break same feature class only** option on the **Placement
    and Editing** tab is selected, and the feature intersecting the
    feature being trimmed is of the same feature class, the feature is
    broken into two features. If the **Break all feature classes**
    option is selected, all features on which the new end point of the
    modified feature falls is broken into two features.

5.  If one of the break options is selected as mentioned in Step 4 and
    the **Display Properties dialog for new features** option is also
    selected on the **Placement and Editing** tab, enter attributes for
    the feature if appropriate. (The **Properties** dialog box will
    appear if user input is required for the new feature being created,
    regardless of the option setting.)

6.  Repeat Steps 3 through 5, or press ESC to exit the command.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If one of the break options on the **Placement and Editing** tab is
  selected and you cancel out of the **Properties** dialog box after
  entering changes, you must specify whether all changes will be
  discarded, or only the current changes. If you choose to discard the
  current changes, the current change is discarded and the command
  continues to the next feature in the select set. **Discard All**
  discards all subsequent changes and exits the command.
- When you trim a feature, the height for the trim point is interpolated
  based on the height values of the two vertices falling before and
  after the trim point. If you have one of the break or coincidence
  options on the **Placement and Editing** tab turned on, the
  intersecting feature will also be modified. The height of the new
  vertex will again be interpolated based on the height values of the
  two vertices falling before and after the connect point.
- The **Properties** dialog box only displays if a new feature is
  created by a break operation and if the **Display Properties dialog
  for new features** option is turned on.
- **Trim to Intersection** will not trim arcs or line geometries. Line
  geometries cannot be created in GeoMedia Professional, but you data
  may contain them as a result of import operations in older versions of
  the product, or they could have been created through automation. You
  can check the geometry type of a feature using the **Geometry
  Information** command.
- **Trim to Intersection** will not work on read-only or non-locatable
  features.
- If multiple trimmable features are within the locate zone of the
  cursor, the
  **[PickQuick](pickquick_dialog_box.htm "PickQuick Dialog Box"){#h131611
  .jumptemplate target="_self"}** dialog box appears for use in
  selecting the feature to trim.
- It is best to edit the warehouse data in a GeoWorkspace that has the
  same projection system as the warehouse to minimize rounding errors in
  the transformation.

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
