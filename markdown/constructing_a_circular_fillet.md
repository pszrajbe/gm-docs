##### Constructing a Circular Fillet in GeoMedia Professional {#t131643 .heading5}

**Construct Circular Fillet** (GeoMedia Professional) lets you construct
a circular fillet (arc) between two unparallel line segments. These two
segments can be on the same feature instance or on different feature
instances that could belong to the same feature class or to different
feature classes.  You can also trim the excess of both segments at their
point of tangency with the fillet.

**Construct Circular Fillet** supports the construction of a fillet
between two line segments of lines, polylines, composite polylines,
polygons, composite polygons, and geometry collections.  In the cases of
polygons or composite polygons, if you choose to trim the excess and the
two line segments that you select to construct a circular fillet cannot
be trimmed in the context of polygons or composite polygons (for
example, the two line segments are contained in different polygons), the
fillet is inserted as a standalone feature and the original feature(s)
is not trimmed.

When the two segments you select are on the same feature instance, if
you choose to trim the excess, the constructed fillet merges with the
selected trimmed segments into the same feature instance, and no new
feature instance is generated.  If you choose not to trim the excess, a
new standalone feature instance is inserted for the constructed fillet.
 You can select the feature class for the new circular fillet.

To Construct a Fillet

1.  Select **Vector \> Geometry \> Edit \> Construct Circular Fillet**.

2.  On the **[Construct Circular
    Fillet](construct_circular_fillet_dockable_control.htm "Construct Circular Fillet Dockable Control"){#h131644
    .jumptemplate target="_self"}** dockable control, select a feature
    class for the fillet being constructed, and ensure that the **Trim
    excess** check box is not selected.

3.  Click to select the first line segment.

4.  Click to select the second line segment.

5.  To place the fillet by entering a radius value, click the **Lock**
    check box to select it; then continue to Step 6.

    OR

    To place the fillet dynamically, ensure that the **Lock** check box
    is not selected, and go to Step 7.

6.  Enter a valid radius value in the **Radius** text box; then click in
    the map window to accept the circular fillet as a separate feature
    instance into the specified feature class.  Go to Step 8.

7.  Move the cursor to dynamically construct the fillet between the two
    selected segments, and click to place the fillet as a separate
    feature instance into the specified feature class.

8.  Press ESC to exit the command.

To Construct a Fillet and Trim Excess

1.  Select **Vector \> Geometry \> Edit \> Construct Circular Fillet**.

2.  Select a feature class for the fillet being constructed.

3.  Click to select the first line segment.

4.  Click to select the second line segment that belongs to the same
    feature instance as the first selected segment.

5.  Click the **Trim excess** check box to select it.

6.  To place the fillet by entering a radius value, click the **Lock**
    check box to select it; then continue to Step 7.

    OR

    To place the fillet dynamically, ensure that the **Lock** check box
    is not selected, and go to Step 8.

7.  Enter a valid radius value in the **Radius** text box; then click in
    the map window to accept the circular fillet.  The fillet is merged
    with the two selected segments, and the segments will be trimmed at
    the point of their tangency with the fillet. Go to step 9.

8.  Move the cursor to dynamically construct the fillet between the two
    selected segments, and click to place the fillet and to merge it
    with the two selected segments.  The segments will be trimmed at the
    point of their tangency with the fillet.

9.  Press ESC to exit the command.  

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The two tangent end points of the fillet must be on the two selected
  segments, respectively, for the fillet to be dynamically displayed.
   If the typed radius is out of range to create a fillet that touches
  both segments, no fillet is displayed and you are prompted to type a
  valid radius to generate a valid fillet.
- If multiple features are within the locate zone of the cursor, the
  **[PickQuick](pickquick_dialog_box.htm "PickQuick Dialog Box"){#h131611
  .jumptemplate target="_self"}** dialog box appears for use in
  selecting the features.
- The map window automatically pans as you digitize to the edge of the
  window area using Autopan.  See [Panning a Map
  Window](panning_in_a_map_window.htm "Panning in a Map Window"){#h131155
  .jumptemplate target="_self"} for more information.
- The **Maintain coincidence** and **Break linear features** settings on
  the [Placement and Editing
  tab](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
  .jumptemplate target="_self"} are supported when you choose not to
  trim the excess.
- You may access the viewing commands while this command is active.
- The
  [Properties](editing_and_reviewing_feature_im.htm "Working with Feature, Image, and Select Set Properties"){#h131259
  .jumptemplate target="_self"} settings are supported in this command.
- **[Undo](undoing_placement_and_editing_mo.htm "Undoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage"){#h131370
  .jumptemplate target="_self"}** and
  **[Redo](redoing_placement_and_editing_mo.htm "Redoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage"){#h131368
  .jumptemplate target="_self"}** are supported in this command.
- You may click in any open map window to select a segment and to
  determine placement of a fillet.
- You may press BACKSPACE to revert to the previous stage of the
  command.
- You may press ESC at any stage of the command to exit.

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
