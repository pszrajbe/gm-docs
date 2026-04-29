##### Copying a Feature Parallel in GeoMedia Professional {#t131624 .heading5}

Use **Copy Parallel** (GeoMedia Professional) to copy a selected linear,
area, or compound feature from a feature class, reference feature,
category, or query in a read or read-write warehouse and to offset it to
a specified distance from the original feature. The copied feature
parallels the shape, angles, and lengths of the original feature
proportionately, and it is created in the active feature class selected
through the **[Copy
Parallel](copy_parallel_dockable_control.htm "Copy Parallel Dockable Control"){#h131625
.jumptemplate target="_self"}** dockable control. You can either enter
the offset distance from the original by key-in or position the copy by
placing data points. Multiple copies may also be placed at different
offsets.

1.  Select **Vector \> Feature \> Copy Parallel**.

2.  Select the feature from a feature class, reference feature,
    category, or query to be copied.

    If the feature selected is from a read-write warehouse, the
    **Target** text box on the **Copy Parallel** dockable control is
    populated with the feature class of the selected feature.

3.  If the feature selected is from a read-only warehouse, select a
    target feature class from the **Target** pull-down list in the
    **Copy Parallel** dockable control

4.  Select the **Lock offset** check box to maintain the offset at a
    given value.

5.  Move the cursor to the appropriate location, or type an offset
    distance for the copied feature in the **Copy Parallel** dockable
    control and press ENTER. (When you manually enter the offset value,
    the offset distance is temporarily locked.)

6.  Check the **Preserve height** check box to preserve the Z values of
    the feature.

7.  Click in the map window to place the feature copy.

8.  If the **Display Properties dialog for new features** option is
    selected on the **[Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** tab of the **Options** dialog box,
    enter the attributes for the new feature in the
    **[Properties](attributes_tab00000174.htm "Attributes Tab (Properties Dialog Box)"){#h131133
    .jumptemplate target="_self"}** dialog box.

9.  You may change the feature class of the copy by selecting a
    different class from the feature class selection field in the **Copy
    Parallel** dockable control.

10. Click to copy the feature to a different location, and change it to
    the new feature class.

11. To place multiple features at the specified offset from the last
    selected feature, press CTRL and continue clicking in the map
    window.

    -OR-

    Select another feature to copy.

12. Press ESC to exit the command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If the target feature class of the copied feature contains required
  values that can not be automatically calculated, the **Properties**
  dialog box appears so that the values can be entered by the user,
  regardless of the settings on the **Options** dialog box.
- The unit and precision for the offset distance are taken from the
  units set on the **Units and Formats ([Units and Formats Tab in
  GeoMedia Professional and GeoMedia
  Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
  .jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
  Essentials and GeoMedia
  Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
  .jumptemplate target="_self"})** tab of the **GeoWorkspace**
  **Coordinate System** dialog box.
- If the **Preserve height** check box is checked, the command copies
  the height values of the original features to the copied features.  If
  un-checked, the Z value is set to the height of the input point. If
  the point is input by a mouse click, it is the default Z value you
  specified on the **Units and Formats** tab, even when snapping to
  other features. When digitizing using precision key-ins, you can
  override the default Z value by typing a different value in the
  **[Precision
  Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
  .jumptemplate target="_self"}** dockable control.
- The **Copy Parallel** command lets you copy a feature to a new feature
  class. If this feature class is not on the legend, the copied feature
  will not be displayed until you add the legend entry because the
  legend controls what is displayed in the map window. Setting the
  **Automatically add legend entries** option on the **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
  .jumptemplate target="_self"}** tab of the **Options** dialog box will
  automatically add a legend entry for the feature class or turn display
  mode on when it is turned off on an existing entry. This option is set
  by default.
- When digitizing or editing data in GeoMedia Professional, you must
  ensure that the GeoWorkspace coordinate system matches the coordinate
  system of the feature class being edited or digitized.  Failure to do
  so can result in data that contains incorrect coordinates.  GeoMedia
  Professional will compare the workspace coordinate system to the
  coordinate system of the feature you select for editing and will warn
  you if there is a mismatch (it will be up to you to rectify the
  mismatch).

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
