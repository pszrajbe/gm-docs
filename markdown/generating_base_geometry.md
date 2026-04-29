##### Generating Base Geometry {#t131602 .heading5}

**Generate Base Geometry** lets you generate topological base geometry
(edges, faces, and nodes) for point, linear, area, and compound feature
classes; it decomposes these features into topological pieces.  The
following table shows the topological types enabled for selection, and
the default selection, given the input feature type:

  -------------------- ------------------------------ -------------------
  Input Feature Type   Topological Types Selectable   Default Selection
  Point                Nodes                          Nodes
  Line                 Edges and Nodes                Edges
  Area                 Edges, Nodes, and Faces        Edges
  Compound             Edges, Nodes, and Faces        Edges
  -------------------- ------------------------------ -------------------

You can also select multiple output types when they are enabled.

This command takes a feature class or query as input and outputs a
read-only query that is appended to the query folder.  The resultant
query has a compound geometry type and contains the following attribute
fields:

- OutputType (integer)---Indicates the output topological type; 1-Edge,
  2-Face,  4-Node.
- FeatureCount (integer) ---Indicates the number of features that
  contribute to the given base geometry.  

Once you select a feature, a default query name, which you can override,
is generated automatically.

1.  Select **Toolbox \> Tools \> Base Geometry \> Generate Base
    Geometry**.
2.  On the **[Generate Base
    Geometry](generate_base_geometry_dialog_box.htm "Generate Base Geometry Dialog Box"){#h131603
    .jumptemplate target="_self"}** [dialog
    box](generate_base_geometry_dialog_box.htm "Generate Base Geometry Dialog Box"){#h131603_2
    .jumptemplate target="_self"}, select a feature class from the
    **Generate base geometry from** drop-down list.
3.  Check the appropriate topological **Output types** check box(es).
4.  *Optional:*  To override the default query name for the output
    results, type a new name in the **Query name** text box.
5.  *Optional:* Enter a query description.
6.  Verify the default option to display the results in a map window, or
    click the **Display in map window** option to remove the checkmark
    and to **not** display the results in a map window.
7.  If you display the results in a map window, accept the active map
    window, select another existing map window, or enter a new map
    window name.
8.  *Optional:* Click **Style** to override the default display style
    for the results using the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box; then click **OK**.
9.  Verify the default option to display the results in a data window,
    or click the **Display in data window** option to remove the
    checkmark and to **not** display the results in a data window.
10. If you display the results in a data window, accept the active data
    window, select another existing data window, or enter a new data
    window name.
11. Click **OK** to generate and to display the base geometry.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Applying a dashed line style or a
patterned line style to area boundaries can often produce undesirable
results when the area boundaries are coincident.  This problem can be
rectified using the **Generate Base Geometry** command.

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
| [Undoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](undoing_placement_and_editing_mo_1.htm){target="_self"}   |
|                                                                               |
| [Redoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](redoing_placement_and_editing_mo.htm){target="_self"}     |
|                                                                               |
| [Setting the Default Height in GeoMedia                                       |
| Professional](setting_the_default_height.htm){target="_self"}                 |
+-------------------------------------------------------------------------------+
