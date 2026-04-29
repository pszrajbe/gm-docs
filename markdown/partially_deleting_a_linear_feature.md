##### Partially Deleting a Linear Feature in GeoMedia Professional {#t131610 .heading5}

**Partial Delete** (GeoMedia Professional) lets you partially delete a
linear feature in a read-write warehouse by having you select the start
and end points of the feature to delineate the portion to be deleted.
 Partial deletion of lines, polylines, composite polylines, arcs, and
linear geometry collections is supported.  (For a geometry collection,
the start and end points entered for partial deletion must reside on the
same linear geometry in the collection.)  This command provides a
right-click menu allowing you to **Cancel Partial Delete** (after
selecting the first point of a feature) or to **Exit** the command.

To Select and Partially Delete a Linear Feature in Object-Action Mode

1.  In a map window, select a linear feature you want to delete
    partially.
2.  Select **Vector \> Geometry \> Delete Geometry \> Partial Delete**.
3.  Click on the feature to define the start point for partial delete.
4.  *Optional:*  Using the right-click menu, you can select **Cancel
    Partial Delete** to cancel the first point and to select another
    point.
5.  Move the cursor to another location within the locate tolerance of
    the selected feature.  The portion of the feature delineated by the
    start point and the cursor location will be highlighted dynamically
    as you move the cursor.
6.  Click to define the end point to delete the portion of the selected
    feature.  The command exits, and the feature remains in the select
    set.

###  {#section .heading3}

To Select and Partially Delete Linear Features in Action-Object Mode

1.  Select **Vector \> Geometry \> Delete Geometry \> Partial Delete**.
2.  Select a linear feature.  If more than one feature is found below
    the cursor, the cursor changes to the Select Tool arrow with
    ellipsis, allowing you to click to open the
    **[PickQuick](pickquick_dialog_box.htm "PickQuick Dialog Box"){#h131611
    .jumptemplate target="_self"}** dialog box for selecting a feature.
3.  The point at which you click the linear feature also defines the
    start point of the segment for deletion.
4.  *Optional:*  Using the right-click menu, you can select **Cancel
    Partial Delete** to cancel the current partial delete.  The command
    remains active to perform another partial delete operation on the
    same or a different feature.
5.  Move the cursor to another location within the locate tolerance of
    the selected feature.  The portion of the feature delineated by the
    start point and the cursor location will be highlighted dynamically
    as you move the cursor.
6.  Click to define the end point and to delete the portion of the
    selected feature.
7.  After partially deleting the linear geometry, the command remains
    active and you are prompted to select a feature.
8.  Continue selecting features to partially delete or end the command
    by pressing ESC or **Exit** from the right-click menu.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- **Partial Delete** is only enabled when there is a read-write
  connection and either one feature or no feature has been selected.
- You can specify a start point or an end point to be on either end of a
  feature.  In such cases, the same geometry type as the selected
  original geometry will always result from the partial deletion.
- After a start point is specified, the portion of the selected feature
  delineated from the start point to the cursor location will be
  highlighted to indicate the portion to be partially deleted as the
  cursor is moved. The cursor must be within the locate tolerance of the
  selected feature for the dynamic deletion to be displayed; otherwise,
  no dynamics will be displayed.
- All vector snapping to the selected feature is always honored while
  doing partial deletion, even when the vector snapping options are not
  selected on the tab.  However, vector snapping to other unselected
  features is not honored.
- The map window automatically pans as you digitize to the edge of the
  window area using Autopan.  See [Panning a Map
  Window](panning_in_a_map_window.htm "Panning in a Map Window"){#h131155
  .jumptemplate target="_self"} for more information.
- You may access the viewing commands while this command is active.
- **[Undo](undoing_placement_and_editing_mo.htm "Undoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage"){#h131370
  .jumptemplate target="_self"}** and
  **[Redo](redoing_placement_and_editing_mo.htm "Redoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage"){#h131368
  .jumptemplate target="_self"}** are supported in this command.
- You may click in any open map window to select a feature and to
  determine a start point and/or an end point for the partial deletion.
- The command will not allow the selected geometry to be deleted
  completely. In such cases where the user specifies the start and end
  points to be the two end points of the selected geometry, a message
  will be displayed and the deletion will not be performed.
- You may press BACKSPACE to revert to the previous stage of the
  command.
- You may press ESC at any stage of the command to exit, or you can
  select **Exit** from the right-click menu.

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
