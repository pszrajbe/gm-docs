##### Moving Feature Geometry, Images, or Labels in GeoMedia Professional and GeoMedia Advantage {#t131278 .heading5}

You use **Move Geometry** (GeoMedia Professional and GeoMedia Advantage)
to move feature geometry, images, or labels from one location in a map
window to another location in the map window. You can select the command
first and then the geometry to be moved (action-object mode) or vice
versa (object-action mode).  In action-object mode, this command remains
active after a move is complete so that you can select and move
additional features.  You can select only single feature at a time in
action-object mode. In object-action mode, you can select multiple
features and then start the command. You can end this command with the
Esc key, by selecting **Exit** from the right-click menu, or starting
certain other commands. Features to be moved and features can be
selected using a map window, a data window (in the case of object-action
mode only), or a query.

All read- write objects in the select set will be moved by **Move
Geometry**.  If the feature is selected from a data window and contains
multiple geometry columns, all geometries for the feature will be moved.

The right-click menu also contains the **Cancel Move** option.  When in
object-action mode, this command is enabled after you have started
moving the selected feature(s).  Upon selection, the move is cancelled,
the selected feature is restored to it\'s previous location and is shown
in dynamics, and the command remains active so that you can move the
selected feature.  In action-object mode, the option is enabled after
you select the feature.  Upon selection, the move is cancelled, the
feature is restored to it\'s previous location and is no longer
highlighted (selected), and the command remains active to perform
another move.

In map windows, moving can be accomplished by clicking and dynamically
dragging a map object, or by selecting two points ("from" and "to"
points). Once you move a map object in a map window using one method,
you can use another method to move it again. For example, you can use
clicking and dragging to move the geometry to a location, and then move
the geometry to another location by selecting two points.

You can use any of the available construction aids to assist in moving
by clicking the right mouse button and selecting the appropriate
construction aid from the right-click menu.  For more information on
each construction aid and for example workflows of how each construction
aid is used, see the [Using Construction
Aids](using_construction_aids.htm "Using Construction Aids in GeoMedia Professional and GeoMedia Advantage"){#h130942
.jumptemplate target="_self"} topic.

1.  Generate select set by selecting features in the map window,
    selecting records in the data window, or running a query.  (Note
    that if select set is built exclusively from records selected in
    data window(s), a map window must be activated before **Move** is
    enabled.)

    OR

    Go to Step 2 and select a feature to move.

2.  Select **Vector \> Geometry \>** **Move**.

    In object-action mode, the select set is validated for a **Move**
    operation.  If the select set does not contain any valid items, an
    error message displays.  If the select set contains at least one
    valid item, the processing continues, and the following prompt
    appears:  Click for origin point, or click and drag to new location.

    Vertices are then displayed for the selected, valid features in the
    active map window.

3.  Move the selected features.  You can accomplish the actual move in
    one of three ways:

    - Origin Point/Destination Point

    With this method, you left click to define an origin point from
    which to begin the move.  The distance from the clicked point to the
    selected features acts like an invisible offset handle for
    performing the move.  The selected features are in dynamics.  You
    can then move the cursor with the selected features **hanging** off
    the cursor.  Upon the **Click to move features to new location**
    prompt, click to define the new location of the features. Selected
    features will be drawn in new position.  

    In the case of object-action mode, features remain selected (in
    current select color), while in action-object mode, the selected
    feature is unselected and the handles disappear.  

    - Click and Drag

    With this method, you left click and drag to move the features to a
    new location.  The selected features are in dynamics.  When you let
    up on the mouse, the features are drawn in the new location.  

    In the case of object-action mode, features remain selected (in
    current select color), while in action-object mode, the selected
    feature is unselected and the handles disappear.

    - Combination (Point to Point/Drag and Release)

    With this method, you click to define an origin point as in the
    Origin Point/Destination Point mode above.  The same prompt displays
    and the selected features are in dynamics.  However, rather than
    simply clicking, you can click, hold, and drag around to define the
    destination point.  Once you release the mouse button, that point
    becomes the destination point.

4.  Once the move is completed using any of the preceding methods, the
    **Move** command is terminated and there is no modification to the
    select set in case of object-action mode.  In action-object mode,
    the command remains active so that other features can be selected
    and moved.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Pressing the Esc key terminates the command.
- You must have a read-write
  [warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
  .expandinginlinetemplate target="_self"}[ Source of geographic data
  for the software.]{#d130799 .expandinginline style="display:none"}
  connection to use this command.
- You can move feature geometry, images, or labels using a data window
  only when a data window is active.
- The "from" point does not have to be a point on the geometry, image,
  or label you want to move. It can be a point selected anywhere in the
  map window.
- You can select multiple features, images, and labels to move with this
  command. See [Selecting Map Objects with the Select
  Tool](selecting_map_objects_with_the_s.htm "Selecting Map Objects with the Select Tool"){#h130879
  .jumptemplate target="_self"},  [Using Fences to Select Map
  Objects](using_fences_to_select_map_objec.htm "Using Fences to Select Map Objects"){#h131229
  .jumptemplate target="_self"}, and [Selecting All Map Objects in a
  Legend
  Entry](selecting_all_map_objects_in_a_l.htm "Selecting All Map Objects in a Legend Entry"){#h131279
  .jumptemplate target="_self"} for more information.
- You can select a combination of objects in map windows and data
  windows to move using this command.
- While a move is in progress, if you click the right button, a
  right-click menu is displayed except with the Click and Drag method.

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
