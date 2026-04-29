##### Extending Two Lines to Intersection in GeoMedia Professional {#t131642 .heading5}

The **Extend Two Lines to Intersection** (GeoMedia Professional) command
lets you extend two lines in a read-write warehouse to their projected
intersection point.  If the intersection point lies on one of the linear
features, only one linear feature will be extended and the feature
containing the intersection point will be trimmed.  (You cannot use this
command to trim two intersecting linear features to their intersection
point.)

This command supports the extension of lines (which will be converted to
polylines), polylines, composite polylines, arcs, and geometry
collections.  When an arc is extended, the tangent to the end point will
be extended from the end point to the intersection, and the arc geometry
will become a composite polyline.  When an arc is trimmed, the sweep
angle of the arc is decreased.

1.  Select **Vector \> Geometry \> Trim and Extend \> Extend \> Extend
    Two Lines to Intersection**.

2.  Hover the cursor over the linear feature to highlight it; then click
    to select the highlighted feature.  If multiple features are within
    the locate tolerance at the cursor position, click to use the
    **[PickQuick](pickquick_dialog_box.htm "PickQuick Dialog Box"){#h131611
    .jumptemplate target="_self"}** dialog box to choose the linear
    feature.  

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The end of the
    selected linear feature that is closest in proximity to the cursor
    location at the time of the click is the end that will be
    extended/trimmed to intersect with another linear feature.

3.  Hover the cursor over the second linear feature to be extended and
    to have the software compute a projected intersection point for the
    two selected features, highlighting the tentative extensions.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If no intersection
    point can be computed, no projected intersection will be displayed
    in the map view and the prompt will indicate that no intersection is
    found.  You must hover over another feature.

4.  Click to accept the extensions of the selected features to the
    projected intersection point.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- When digitizing or editing data in GeoMedia Professional, you must
  ensure that the GeoWorkspace coordinate system matches the coordinate
  system of the feature class being edited or digitized.  Failure to do
  so can result in data that contains incorrect coordinates.  GeoMedia
  Professional will compare the workspace coordinate system to the
  coordinate system of the feature you select for editing and will warn
  you if there is a mismatch (it will be up to you to rectify the
  mismatch).
- When the mouse cursor is moving, only linear features will be
  highlighted.  The location of the click selects the feature to be
  extended, the particular component geometry of the feature to be
  extended (in the case of a geometry collection), and the end of the
  geometry that will be extended.
- If multiple features are within the locate zone of the cursor, the
  **[PickQuick](pickquick_dialog_box.htm "PickQuick Dialog Box"){#h131611_2
  .jumptemplate target="_self"}** dialog box appears for use in
  selecting the features.
- When two valid linear features are selected, the extended/trimmed path
  will be shown in the map window, and you will be prompted to click to
  accept.
- If some features can be located within the positional tolerance at the
  end point, the segment is extended by adding a new end point.
   Otherwise, the segment is extended by moving the end point to the
  intersection point.
- The map window automatically pans as you digitize to the edge of the
  window area using Autopan. See [Panning a Map
  Window](panning_in_a_map_window.htm "Panning in a Map Window"){#h131155
  .jumptemplate target="_self"} for more information.
- The **Maintain coincidence** and **Break linear features** settings on
  the **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
  .jumptemplate target="_self"}**
  [tab](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
  .jumptemplate target="_self"} are supported in this command.
- You may access the viewing commands while this command is active.
- **[Undo](undoing_placement_and_editing_mo.htm "Undoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage"){#h131370
  .jumptemplate target="_self"}** and
  **[Redo](redoing_placement_and_editing_mo.htm "Redoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage"){#h131368
  .jumptemplate target="_self"}** are supported in this command.
- You may click in any open map window to select features for extension.
- You may press ESC to deselect a feature.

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
