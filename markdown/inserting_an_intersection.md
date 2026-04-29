##### Inserting an Intersection in GeoMedia Professional {#t131651 .heading5}

**Vector \> Geometry \> Edit \> Insert Intersection** (GeoMedia
Professional) allows you insert a vertex at the intersection point of
two or more crossing geometries. The intersection geometries can be from
a linear feature, a point feature, or an area boundary. The behavior of
this command is dependent upon the following settings on the
**[Placement and
Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
.jumptemplate target="_self"}** tab of the **Options** dialog box. You
should be aware of these settings before using this command to ensure
you achieve the appropriate results:

- Maintain coincidence
- Break linear features
  - Break same feature class only
  - Break all feature classes

To Insert an Intersection

1.  Select **Vector \> Geometry \> Edit \> Insert Intersection**.

    The select set is cleared of any selected items, and the cursor
    changes to a crosshair with a selection circle.

2.  Move the cursor over the feature near the intersecting geometry.

    The closest intersection is automatically calculated, and a point is
    displayed in dynamics at that location.

3.  While the dynamic point is displayed, click to insert the
    intersection.

    - If the **Maintain coincidence** box on the **Options** dialog box
      is checked, a vertex is inserted on all features at the located
      intersection. If the **Maintain coincidence** box is not checked,
      a vertex is only inserted on the single geometry nearest to the
      cursor.
    - If the **Break same feature class only** option is selected and
      the features are the same feature class, each linear feature is
      broken into two features. Area features cannot be broken at a
      single point and thus will only have a vertex inserted at the
      intersection point.
    - If the **Break all feature classes** option is selected, all
      linear features that intersect are broken into two features at the
      intersection point. Area features cannot be broken at a single
      point and thus will only have a vertex inserted at the
      intersection point.

    If a break occurs, and if the **Display Properties dialog for new
    features** option on the **Placement and Editing** tab is selected,
    enter the attributes for the new feature in the
    **[Properties](properties_dialog_box.htm "Properties Dialog Box"){#h131215
    .jumptemplate target="_self"}** dialog box; then click **OK**. (The
    **Properties** dialog box will appear if there are required
    attributes in the new feature being created, regardless of the
    option setting.)

4.  Select another feature containing an intersection, or press ESC to
    exit.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If you cancel out of the **Properties** dialog box after entering
  changes, you must specify whether all changes will be discarded, or
  only the current changes. If you choose to discard the current
  changes, the current change is discarded and the command continues to
  the next feature in the select set. **Discard All** discards all
  subsequent changes and exits the command.
- When you insert an intersection, the shape of the existing geometry is
  not modified; therefore, the Z value you receive is always the Z value
  of the existing data at the point of intersection. The Z value for the
  inserted points is a point on the original geometry.
- Search for an intersection stops at the boundary of a map view. If
  there is no intersection in the current map view for the feature being
  located, no intersection will be highlighted.
- If one or more of the intersecting features is read-only, the
  intersection is inserted in all writable features, and read-only
  features are not updated.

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
