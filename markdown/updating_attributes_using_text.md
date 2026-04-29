##### Updating Attributes Using Text in GeoMedia Professional {#t131584 .heading5}

Use **Update Attributes Using Text** (GeoMedia Professional) to update
geometry feature class attributes using spatially related text or label
features. The attributes to be updated can be either character or
numeric.  You can use this command on features in feature classes,
queries, categories, reference features, and select sets.  

The updating is performed by copying the text string stored in the
geometry of the feature into the selected column in the output feature
class or query.  If the feature class is an area feature class, the text
from the text feature whose origin falls within the area is used to
update the feature class attribute. If the feature class is a point,
linear, or text feature class, the text of the closest text feature is
used to update the feature class attribute. If the closest text feature
contains a geometry collection, the text from the first geometry in the
collection is used to update the feature class attribute.  

When dealing with a composite text collection, this command updates the
target attribute with the entire composite text string.  For a standard
text collection or nested text collection, the command updates the
target attribute with the first text item in the collection.

Before using this command, you must have a connection open to a
read-write warehouse.   The query created using **Insert Label** can
also be selected for updating attributes in the output feature class or
query.

**Update Attributes Using Text** detects the following error conditions
and writes them to a log file:

### Area Features {#area-features .heading3}

- No text features found inside an area.
- Multiple text features found inside an area.
- Area feature has invalid or null geometry.

### Linear, Point, and Text Features {#linear-point-and-text-features .heading3}

- No text features found within distance of a line feature.
- Multiple text features found within distance of a line feature.
- Linear feature has invalid or null geometry.
- No text features found within distance of a point feature.
- Multiple text features found within distance of a point feature.
- Point feature has invalid or null geometry.
- No text features found within distance of a text feature.
- Multiple text features found within distance of a text feature.
- Text feature has invalid or null geometry.

### Numeric Attributes: {#numeric-attributes .heading3}

- Failed to convert text to numeric value (also appends the
  corresponding system error - Type mismatch, Data type conversion
  error, and so forth).

To Update Attributes Using Text

1.  Select **Vector \> Attributes \> Update \> Update Attributes Using
    Text**.
2.  On the **[Update Attributes Using
    Text](update_attributes_using_text_dia.htm "Update Attributes Using Text Dialog Box"){#h131585
    .jumptemplate target="_self"}** dialog box, select an appropriate
    geometry feature class, query, reference feature, category, or
    feature in a select set from the **Update features in** treeview.
3.  From the **Attribute to update** drop-down list, select an
    appropriate character or numeric attribute.
4.  From the **Update text from** drop-down list, select an appropriate
    text or label feature class or query.
5.  When loading text to point, linear, or text features, type the
    appropriate search distance, and select the unit of measure from the
    drop-down list of the **Distance** field.  (This field is disabled
    for area features and when the same text feature class/query is
    selected in both **Update features in** and **Update text from**.)
6.  *Optional:* Change the default error filename, or click **Browse**
    to select a different path and file name.
7.  Click **Apply** to update the selected attribute for the selected
    geometry feature class or query in the database.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- For selected features there is an additional node in the treeview for
  select sets.
- After selecting an attribute from the **Attribute to update**
  drop-down list, hovering the cursor over the attribute name displays a
  tooltip indicating the type of field selected.
- **Update Attributes Using Text** does not create a new attribute. It
  only updates an existing attribute.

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
| [Undoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](undoing_placement_and_editing_mo_1.htm){target="_self"}   |
|                                                                               |
| [Redoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](redoing_placement_and_editing_mo.htm){target="_self"}     |
|                                                                               |
| [Setting the Default Height in GeoMedia                                       |
| Professional](setting_the_default_height.htm){target="_self"}                 |
+-------------------------------------------------------------------------------+
