##### Rotating Features in GeoMedia Professional {#t131646 .heading5}

**Rotate** (GeoMedia Professional) lets you interactively rotate one or
more existing feature geometries or labels from a read-write connection.
 You can rotate all geometry types except images.  You can select the
command first and then the geometry to be rotated (action-object mode)
or vice versa (object-action mode).  This command displays the **[Rotate
Geometry](rotate_geometry_dockable_control.htm "Rotate Geometry Dockable Control"){#h131647
.jumptemplate target="_self"}** dockable control to view the current
rotation angle and also to define the angle to which the selected
features are to be rotated.  During rotation, the angle shown in the
dockable control is in the unit and precision set on **Units and Formats
([Units and Formats Tab in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **Coordinate System** dialog
box, but if you snap the cursor to some feature, the actual angle is
shown, ignoring the precision setting.  You can lock the displayed angle
value by pressing the **Lock** button.  If you need to undo rotation,
the **Undo** command lets you undo all rotated features in a single
rotate operation.  In action-object mode, this command remains active
after a rotate is complete so that you can select and rotate additional
features.  You can end this command with Esc, **Exit** from the **Rotate
Geometry** right-click menu, and by starting certain other commands.

There are two commands on the **Rotate Geometry** right-click menu:
**Exit** and **Cancel Rotate**.  Selecting **Cancel Rotate** in
action-object mode allows you to select another feature for rotation,
while in object-action mode, it allows you to select another base point
for rotation.  Selecting **Exit** exits the command.  If a rotation has
begun, you will be prompted to confirm the exit.

To Select and Rotate Features in Object-Action Mode

1.  In a map window, select the feature(s) you want to rotate.

2.  Select **Vector \> Geometry \> Rotate**.

    The feature(s) that can be rotated is displayed in dynamics.

3.  Select a base point about which to rotate the feature(s) by snapping
    to an existing feature or by typing a value in the **[Precision
    Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
    .jumptemplate target="_self"}** dockable control.

    Snap glyphs are displayed as the mouse moves over the existing
    feature(s).

4.  Select the Lock checkbox on the [Rotate
    Geometry](rotate_geometry_dockable_control.htm "Rotate Geometry Dockable Control"){#h131647_2
    .jumptemplate target="_self"} dockable control; then type the angle.

    OR

    Continue with Step 5.

5.  Move the mouse cursor to display the feature(s) rotated in dynamics
    about the base point.  The rotated angle is the angle made by the
    line joining the mouse cursor and the base point with respect to the
    positive X-axis.

    Snap glyphs are displayed as the mouse moves over the existing
    feature(s).

6.  Click to accept the end point and to rotate the feature(s).

    The command exits, and the features remain in the select set.

To Select and Rotate Features in Action-Object Mode

1.  Select **Vector \> Geometry \> Rotate**.

2.  Select the feature to be rotated.

    The feature is shown in dynamics.

3.  Select a base point about which to rotate the feature(s) by snapping
    to an existing feature or by typing a value in the **[Precision
    Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841_2
    .jumptemplate target="_self"}** dockable control.

    Snap glyphs are displayed as the mouse moves over the existing
    feature(s).

4.  Select the Lock check box on the **[Rotate
    Geometry](rotate_geometry_dockable_control.htm "Rotate Geometry Dockable Control"){#h131647_3
    .jumptemplate target="_self"}** dockable control; then type the
    angle.

    OR

    Continue with Step 5.

5.  Move the mouse cursor to display the feature(s) rotated in dynamics
    about the base point.  The rotated angle is the angle made by the
    line joining the mouse cursor and the base point with respect to the
    positive X-axis.

    Snap glyphs are displayed as the mouse moves over the existing
    feature(s).  

6.  Click to accept the end point and to rotate the feature(s).

    The feature is rotated.  The command remains active and you are
    prompted to select a feature.

7.  Continue selecting features to rotate or end the command by pressing
    Esc or **Exit** from the right-click menu.

+------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                               |
|                                                                        |
| [Editing Feature Geometry](131580.htm){target="_self"}                 |
|                                                                        |
| [Using Construction Aids in GeoMedia Professional and GeoMedia         |
| Advantage](using_construction_aids.htm){target="_self"}                |
|                                                                        |
| [Changing a Feature Class in GeoMedia                                  |
| Professional](changing_a_feature_class.htm){target="_self"}            |
|                                                                        |
| [Adding and Continuing Feature Geometry in GeoMedia                    |
| Professional](adding_and_continuing_feature_gmp.htm){target="_self"}   |
|                                                                        |
| [Updating Attributes in GeoMedia Professional and GeoMedia             |
| Advantage](updating_attributes.htm){target="_self"}                    |
|                                                                        |
| [Updating Attributes Using Text in GeoMedia                            |
| Professional](updating_attributes_using_text.htm){target="_self"}      |
|                                                                        |
| [Copying Attribute Definitions in GeoMedia                             |
| Professional](copying_attribute_definitions.htm){target="_self"}       |
|                                                                        |
| [Copying Attributes in GeoMedia                                        |
| Professional](copying_attributes.htm){target="_self"}                  |
|                                                                        |
| [Working with Feature, Image, and Select Set                           |
| Properties](editing_and_reviewing_feature_im.htm){target="_self"}      |
|                                                                        |
| [Editing Feature                                                       |
| Geometry](editing_feature_geometry_gmp.htm){target="_self"}            |
|                                                                        |
| [Generating Base                                                       |
| Geometry](generating_base_geometry.htm){target="_self"}                |
|                                                                        |
| [Simplifying Geometry in GeoMedia Professional and GeoMedia            |
| Advantage](216232.htm){target="_self"}                                 |
|                                                                        |
| [Smoothing Geometry in GeoMedia Professional and GeoMedia              |
| Advantage](216263.htm){target="_self"}                                 |
|                                                                        |
| [Moving Feature Geometry, Images, or Labels in GeoMedia Professional   |
| and GeoMedia                                                           |
| Advantage](moving_feature_geometry_images_o.htm){target="_self"}       |
|                                                                        |
| [Deleting Feature                                                      |
| Geometry](deleting_feature_geometry_gmp.htm){target="_self"}           |
|                                                                        |
| [Partially Deleting a Linear Feature in GeoMedia                       |
| Professional](partially_deleting_a_linear_feature.htm){target="_self"} |
|                                                                        |
| [Splitting Features in GeoMedia Professional and GeoMedia              |
| Advantage](splitting_features.htm){target="_self"}                     |
|                                                                        |
| [Merging Features in GeoMedia Professional and GeoMedia                |
| Advantage](merging_features.htm){target="_self"}                       |
|                                                                        |
| [Copying Features in GeoMedia Professional and GeoMedia                |
| Advantage](copying_features.htm){target="_self"}                       |
|                                                                        |
| [Copying a Feature Parallel in GeoMedia                                |
| Professional](copying_a_feature_parallel.htm){target="_self"}          |
|                                                                        |
| [Spinning Geometry](spinning_geometry_gmp.htm){target="_self"}         |
|                                                                        |
| [Trimming Linear Features in GeoMedia                                  |
| Professional](trimming_linear_features_dynamic.htm){target="_self"}    |
|                                                                        |
| [Trimming a Linear Feature to Intersection in GeoMedia                 |
| Professional](trimming_a_linear_feature.htm){target="_self"}           |
|                                                                        |
| [Extending a Linear Feature in GeoMedia                                |
| Professional](extending_a_linear_feature_dynamic.htm){target="_self"}  |
|                                                                        |
| [Extending a Linear Feature to an Intersection in GeoMedia             |
| Professional](extending_a_linear_feature.htm){target="_self"}          |
|                                                                        |
| [Extending Two Lines to Intersection in GeoMedia                       |
| Professional](extending_two_lines_to_intersection.htm){target="_self"} |
|                                                                        |
| [Constructing a Circular Fillet in GeoMedia                            |
| Professional](constructing_a_circular_fillet.htm){target="_self"}      |
|                                                                        |
| [Reversing Direction in GeoMedia                                       |
| Professional](reversing_direction.htm){target="_self"}                 |
|                                                                        |
| [Redigitizing Geometry in GeoMedia Professional and GeoMedia           |
| Advantage](redigitizing_geometry.htm){target="_self"}                  |
|                                                                        |
| [Inserting an Intersection in GeoMedia                                 |
| Professional](inserting_an_intersection.htm){target="_self"}           |
|                                                                        |
| [Deleting Features](deleting_features_gmp.htm){target="_self"}         |
|                                                                        |
| [Undoing Placement and Editing Modifications in GeoMedia Professional  |
| and GeoMedia                                                           |
| Advantage](undoing_placement_and_editing_mo_1.htm){target="_self"}     |
|                                                                        |
| [Redoing Placement and Editing Modifications in GeoMedia Professional  |
| and GeoMedia                                                           |
| Advantage](redoing_placement_and_editing_mo.htm){target="_self"}       |
|                                                                        |
| [Setting the Default Height in GeoMedia                                |
| Professional](setting_the_default_height.htm){target="_self"}          |
+------------------------------------------------------------------------+
