##### Undoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage {#t131367 .heading5}

Use **Home \>** **Edit \> Undo** (GeoMedia Professional and GeoMedia
Advantage) to undo modifications made by the placement and editing
commands. **Undo** is disabled until you have used any of the placement
and editing commands to make database changes. Once enabled, **Undo**
remains enabled until you use it to undo all the database changes made
by any preceding placement and editing commands. It will then remain
disabled until you use the
**[Redo](redoing_placement_and_editing_mo.htm "Redoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage"){#h131368
.jumptemplate target="_self"}** command or execute another placement and
editing command. You can undo changes sequentially only.

When you open the **Edit** menu after you have made a database change,
the text for the **Undo** command on the menu indicates the next
undoable operation (for example, **Undo Move**).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- A single operation consists of one or more database changes, depending
  on the placement or editing command. For example, if you use **Move**
  to move a single feature, Move makes a single database change (the
  change of the geometry of a single feature instance). **Undo** then
  moves the single feature back to its original position. If, however,
  you used **Move** to move several features in a select set, multiple
  database changes would occur (the change of the geometry of every
  feature instance in the select set). In this case, using **Undo** once
  moves all the features back to their original locations.
- The **Undo** buffer can become very large during a long work session
  and thus begin to affect software performance. In such cases, you can
  clear the buffer by turning **Undo** off and on again with the
  **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
  .jumptemplate target="_self"}** tab of the **Options** dialog box. You
  can also reduce the **Undo** buffer size through the **Placement and
  Editing** tab.
- Certain commands automatically empty the undo buffer: **Edit
  Connection**, **Apply Spatial Filter by View**, **Apply Spatial Filter
  by Area** and **Apply Spatial Filter by Fence** when the **Apply to
  GeoWorkspace** option is selected, **Spatial Filters** when applying a
  filter to a feature that has been modified with **Undo** turned on,
  and **GeoWorkspace Coordinate System**.
- The **Undo** buffer is held for the current session only.
- **Undo** will undo all operations associated with an action. For
  example, if you insert a feature and break a second feature
  automatically, **Undo** will undo the insert and the break.
- If a feature is edited such that it is no longer in the results of a
  query, legend entry or data window, the edit cannot be undone. For
  example, if a feature in a map window is edited or moved so that it is
  no longer within the constraints of an existing spatial filter, the
  edit to that feature cannot be undone. This limitation does not apply
  to delete operations. All delete operations are undoable.
- **Undo** cannot be performed while a placement and editing command is
  active -- you must exit the command prior to performing **Undo**.
- You cannot use **Undo** following a cut or paste operation.
- If autonumber fields are defined for a feature class in an SQL Server
  or Access 2000 warehouse, using the **Undo** and **Redo** commands on
  features from the feature class will cause the autonumber fields to be
  incremented in some cases. The previous autonumber field values will
  not be preserved.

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
| [Inserting an Intersection in GeoMedia                                        |
| Professional](inserting_an_intersection.htm){target="_self"}                  |
|                                                                               |
| [Deleting Features](deleting_features_gmp.htm){target="_self"}                |
|                                                                               |
| [Redoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](redoing_placement_and_editing_mo.htm){target="_self"}     |
|                                                                               |
| [Setting the Default Height in GeoMedia                                       |
| Professional](setting_the_default_height.htm){target="_self"}                 |
+-------------------------------------------------------------------------------+
