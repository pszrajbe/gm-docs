##### Trimming Linear Features in GeoMedia Professional {#t131631 .heading5}

**Trim** in (GeoMedia Professional) allows you to trim linear features
the exact distance you need.  You can specify this distance dynamically
by moving the cursor in the map window or by typing the distance on the
**[Trim](trim_dockable_control.htm "Trim Dockable Control"){#h131632
.jumptemplate target="_self"}** [dockable
control](trim_dockable_control.htm "Trim Dockable Control"){#h131632_2
.jumptemplate target="_self"}. **Trim** is similar to **[Trim to
Intersection](trimming_a_linear_feature.htm "Trimming a Linear Feature to Intersection in GeoMedia Professional"){#h131635
.jumptemplate target="_self"}** (GeoMedia Professional), but it does not
require that the trimming occur at the intersection of another feature
in the map window.

**Trim** supports the trimming of lines, polylines, composite polylines,
and arcs.  When an arc is trimmed, the sweep angle of the arc is
decreased as the cursor is moved.  Geometry collections are also
supported.

**Trim** honors the coincident settings, properties, and break settings
on the **[Placement and
Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
.jumptemplate target="_self"}** tab of the **Options** dialog box.  It
also honors auto pan, and vector snap with snap glyphs displayed when
trimming.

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

1.  Connect to a read-write warehouse.

2.  Select **Vector \> Geometry \> Trim and Extend \> Trim \> Trim** to
    open the
    **[Trim](trim_dockable_control.htm "Trim Dockable Control"){#h131632_3
    .jumptemplate target="_self"}** dockable control.

3.  Hover the cursor over the linear feature to be trimmed.

4.  If only one feature is within the locate tolerance, click to select
    the highlighted feature.  The end of the selected linear feature
    that is closest in proximity to the cursor location at the time of
    the click is the end to be trimmed.

    If multiple features are within the locate tolerance, click to
    display the
    **[PickQuick](pickquick_dialog_box.htm "PickQuick Dialog Box"){#h131611
    .jumptemplate target="_self"}** dialog box (or if the **Always
    display PickQuick dialog on locate** option has been selected from
    the **[SmartLocate](smartlocate_tab.htm "SmartLocate Tab"){#h130912
    .jumptemplate target="_self"}** tab, the **PickQuick** dialog box
    will automatically appear) ; then choose the feature to be trimmed.
     The end of the selected linear feature that is closest in proximity
    to the cursor location at the time of **PickQuick** invocation is
    the end to be trimmed.

    Continue with Step 5.

    -OR-

    Check the **Lock** check box on the dockable control to enable and
    lock the **Distance** field at the current distance.

    Go to Step 7.

5.  Move the cursor along the feature.

    The selected feature is dynamically trimmed as the cursor is moved,
    the **Distance** field on the dockable control is dynamically
    updated, the vector snap option is honored, and the snap glyphs are
    displayed.

6.  Click to trim.

    The feature is trimmed, and a vertex is placed at the trim point.
     If the new vertex was snapped onto an existing feature (through an
    on-element snap only), coincidence and/or break processing are
    performed if those options are set.

    Go to Step 9.

7.  Type the appropriate distance.

    The selected feature is dynamically trimmed the distance specified
    on the control.

8.  Click to trim.

    The feature is trimmed the specified distance, and a vertex is
    placed at the trim point.  

9.  Select another feature, or press ESCAPE to exit the command.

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
