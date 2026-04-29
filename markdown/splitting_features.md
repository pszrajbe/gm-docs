##### Splitting Features in GeoMedia Professional and GeoMedia Advantage {#t131613 .heading5}

Use **Split Feature** (GeoMedia Professional and GeoMedia Advantage) to
split one or more features in a read-write warehouse, which copies the
attributes from the old feature(s) to the new feature(s). You can split
features having a single linear or areal geometry (polygon, boundary,
composite polygon, polyline, composite polyline, and arc) or a feature
comprised of a collection of discontiguous geometries.  This command
gives you a choice in the type of split geometry to digitize during a
split operation by using the **Split by Polyline** mode, the **Split by
Polygon** mode, the **Split by Point** mode, or the **Split by Existing
Features** mode.

You can also use construction aids to construct the points for
digitizing the split geometry.  For more information on construction
aids, see the *[Using Construction
Aids](using_construction_aids.htm "Using Construction Aids in GeoMedia Professional and GeoMedia Advantage"){#h130942
.jumptemplate target="_self"}* topic.  The construction aids are access
from the **Split Feature** right-click menu, which in addition to the
aids available to this command, contains the **Perform Split** and
**Exit** commands.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When digitizing or editing data in
GeoMedia Professional or GeoMedia Advantage, you must ensure that the
GeoWorkspace coordinate system matches the coordinate system of the
feature class being edited or digitized.  Failure to do so can result in
data that contains incorrect coordinates.  GeoMedia Professional and
GeoMedia Advantage will compare the workspace coordinate system to the
coordinate system of the feature you select for editing and will warn
you if there is a mismatch (it will be up to you to rectify the
mismatch).

To Split Features with Simple Geometries

1.  Select the feature(s) to be split.

2.  Select **Vector \> Feature \> Split**.

3.  Select the **Split by Polyline** mode on the **[Split
    Feature](split_feature_dockable_control.htm "Split Feature Dockable Control"){#h131614
    .jumptemplate target="_self"}** dockable control.

4.  Place the first point of the line that will intersect the feature by
    clicking the left mouse button.

5.  Place the next point(s) of the intersecting line, or place the final
    point by double clicking the left mouse button.

    If the **Use existing geometry when digitizing** option has been
    selected on the **[Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** tab of the **Options** dialog box, a
    portion of a bisecting feature that extends across the feature can
    be used to split the features. While digitizing the split line, snap
    into a bisecting feature at two points, and the portion of the
    bisection feature between them will be highlighted. If this option
    is not selected, a straight two-point line will be highlighted that
    ignores the bisecting feature.

6.  If the **Display Properties dialog for new features** option is
    selected, enter the attributes for each of the new features in the
    **[Properties](attributes_tab00000174.htm "Attributes Tab (Properties Dialog Box)"){#h131133
    .jumptemplate target="_self"}** dialog box as it is displayed for
    each feature (the attributes that appear in the **Properties**
    dialog box are the attributes of the original feature).

7.  Click **OK**.

To Split Features Containing Geometry Collections

1.  Select the feature(s) to be split.
2.  Select **Vector \> Feature \> Split**.
3.  Select the **Split by Polygon** mode on the **[Split
    Feature](split_feature_dockable_control.htm "Split Feature Dockable Control"){#h131614_2
    .jumptemplate target="_self"}** dockable control.
4.  Digitize the split polygon.
5.  Double click to complete the digitization of the split polygon and
    to execute the split operation.

To Split a Linear Feature with the Split by Point Mode

1.  Select the feature(s) to be split.
2.  Select **Vector \> Feature \> Split**.
3.  Select the **Split by Point** mode on the **[Split
    Feature](split_feature_dockable_control.htm "Split Feature Dockable Control"){#h131614_3
    .jumptemplate target="_self"}** dockable control.
4.  Move the cursor to the point on the feature at which you want to
    perform the split.
5.  Click to perform the split operation on the geometry at the
    highlighted point.

To Split Features with the By Existing Features Mode

1.  Place a feature in the select set.
2.  Select **Vector \> Feature \> Split**.
3.  Select the **Split by Existing Features** mode on the dockable
    control.
4.  Select one or more features that would split the feature.
5.  Double click or right click and select **Perform Split** to perform
    the split.

Using Construction Aids to Split Features

1.  Place a feature in the select set.
2.  Select **Vector \> Feature \> Split**.
3.  On the **Split Feature** dockable control, select the **Split by
    Polygon** mode.
4.  Right click to open the right-click menu.
5.  Select the **[X and
    Y](using_the_x_and_y_construction_aid.htm "Using the X and Y Construction Aid"){#h131107
    .jumptemplate target="_self"}** construction aid.
6.  Type coordinate values for X and Y in the **[X and
    Y](x_and_y_dockable_control.htm "X and Y Dockable Control"){#h131109
    .jumptemplate target="_self"}** dockable control; then click in map
    window to accept the point.
7.  Press Esc to end the construction aid and to return to **Split
    Feature**.
8.  Continue to place a few points and double click or right click to
    perform the split.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If you cancel out of the **Properties** dialog box after entering
  changes, you must specify whether all changes will be discarded, or
  only the current changes. If you choose to discard the current
  changes, the current split is discarded, and the command continues to
  the next feature in the select set. **Discard All** discards all
  subsequent splits and exits the command.
- The splitting line can be digitized using stream digitizing.
- The splitting line can cross the feature(s) multiple times to create
  more than one split feature.
- When splitting an arc, the original arc is split into two arcs.
- When splitting a line geometry, it is replaced by a polyline.
- When splitting a feature, the Z value you receive is always the
  interpolated Z value of the existing data, except for when you are
  splitting areas. For areas, the split line is new data, therefore the
  Z value you receive is always the default Z value you specified on the
  **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
  .jumptemplate target="_self"}** tab or the **[Default
  Height](setting_the_default_height.htm "Setting the Default Height in GeoMedia Professional"){#h131620
  .jumptemplate target="_self"}** dockable control in GeoMedia
  Professional and GeoMedia Advantage. When digitizing the split line
  using precision key-ins, you can override the default Z value by
  typing a different value in the **[Precision
  Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
  .jumptemplate target="_self"}** dockable control. Snapping to an
  existing feature will take the Z value of the snapped point unless the
  **Use default height value instead of height at snap point during
  placement** option is set on the **Placement and Editing** tab.
- If **Split by Existing Features** mode is selected, the height of the
  existing polygon is also considered for splitting unless **Use default
  height value instead of height at snap point during placement** option
  is set on the Placement and Editing tab. This is applicable for all
  types of geometries.
- If **Use default height value instead of height at snap point during
  placement** option is set, and if the user digitizes at snap points of
  the feature being split, then the default height is applied at the
  snap points. For other points, which are not snap points, interpolated
  z value is applied. This is applicable to all types of geometries.
- If both **Use default height value instead of height at snap point
  during placement** and **Split by Existing Features** mode are
  selected, **Use default height value instead of height at snap point
  during placement** mode takes precedence for z value. This is
  applicable to all types of geometries.
- When the **Display Properties** **dialog for new features** option is
  selected on the **Placement and Editing** tab of the **Options**
  dialog box, the
  **[Properties](attributes_tab00000174.htm "Attributes Tab (Properties Dialog Box)"){#h131133_2
  .jumptemplate target="_self"}** dialog box is displayed for the new
  features. The **Properties** dialog box will appear if user input is
  required for the new feature being created, regardless of the option
  setting. In both cases, the attributes are copied to both new
  features.
- When snapping to an existing feature with the **Use existing geometry
  when digitizing** option on the **Placement and Editing** tab
  selected, the existing feature between the snap points will be used as
  a portion of the split line.  If the existing feature is an area
  geometry, press TAB to reverse the direction of the highlight between
  snaps on the feature.
- If the **Maintain coincidence** option on the **Placement and
  Editing** tab is selected, any features coincident to the split
  feature will have vertices inserted at the intersection points.
- The **Split features** command ignores the **Break linear features**
  option.
- Precision key-ins may be used at any time instead of clicking with the
  left mouse button to place the split geometry.
- You can terminate the split by pressing ESC.
- Double clicking ends digitizing of the split line and discards the
  double-clicked point.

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
