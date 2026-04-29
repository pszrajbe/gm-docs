##### Changing a Feature Class in GeoMedia Professional {#t131581 .heading5}

When you collect data using other software packages and import it into
the software, some of the features may have the wrong feature class.
 This is especially true for CAD data in which all the features were
collected into a single file.  Use **Change Feature Class** (GeoMedia
Professional) to convert/copy one or more of these features from the
current feature class to another feature class in a read-write
warehouse.  This command supports converting/copying point, line, and
area features to a compatible destination feature class and copying the
values of the matching attribute fields, in addition to the geometry,
from the source feature class into the target feature class.\
 \
To change a feature class, you select the feature(s) to be reclassified
and then the target feature class.  The **Change Feature Class** command
filters the set of available target feature classes, depending on the
geometry type of the feature in the select set.   This command updates
all open windows to reflect the change of feature class (the input
features may change symbology, they may vanish, or they may appear).
 Source features can be from a read-write or a read-only warehouse, or
both, but the target feature class must be from a read-write warehouse
only.  The **Change Feature Class** command has been enhanced to support
feature classes in categories and reference features.\
 \
By checking the **Delete original feature** check box on the **Change
Feature Class** dialog box, this command deletes the selected feature
instance(s) only from the read-write source once the change operation is
completed.  Unchecking this option will not delete the originating
feature(s).  This option is not available if all the originating
feature(s) belong to a read-only warehouse.\
 \
By checking the **Copy values from matching attributes** check box on
the **Change Feature Class** dialog box, you can also copy matching
attribute fields and the geometry to the destination feature class.
 When on, this option takes precedence over the **Copy attributes from
previous feature** option (**[Placement and
Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
.jumptemplate target="_self"}** tab, **Options** dialog box).  However,
if the **Copy values from matching attributes** option is not on, and
the **Copy attributes from previous feature** option is on, for the case
where there are multiple features from the same feature class in the
select set, the values entered for the attributes (both matching and
non-matching) are carried over to subsequent features.

To Use the Change Feature Class Command

1.  In a map window, create a select set that contains the feature(s)
    that you want to reclassify.

    OR

    In a data window, select the row(s) for the feature(s) that you want
    to reclassify.

2.  *Optional:*  To display the
    **[Properties](attributes_tab00000174.htm "Attributes Tab (Properties Dialog Box)"){#h131133
    .jumptemplate target="_self"}** dialog box for each reclassified
    feature so that you can enter attribute values, select ![Application
    button](o441016.png){#f441016 .hgdalloutputslinkedgeomediatemplate
    height="24" width="45" vspace="0" hspace="0" align="bottom"
    border="0"} **\> Options**, and do the following:
    - On the **Options** dialog box, click the **[Placement and
      Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
      .jumptemplate target="_self"}** tab.
    - Check the **[Display
      Properties](display_properties_dialog_box.htm "Display Properties Dialog Box"){#h131245
      .jumptemplate target="_self"}** dialog box for new features check
      box; then click **OK**.

3.  Select **Vector \> Feature \> Change**.

4.  From the **Target feature class** drop-down list on the **[Change
    Feature
    Class](change_feature_class_dialog_box.htm "Change Feature Class Dialog Box"){#h131582
    .jumptemplate target="_self"}** dialog box, navigate to the
    warehouse connection or the category that contains the target
    feature class or the reference feature that you want; then select
    the feature class.

5.  *Optional:*  Check the **Copy values from matching attributes**
    check box.

6.  *Optional:*  Check the **Delete original feature** check box.

7.  Click **OK**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the select set
    contains features of different geometry types, then the command will
    list target feature classes having compound geometry type only.  In
    the case where none of the read-write connections have compound
    feature classes, then an appropriate error message is displayed.

    Each feature in the select set is highlighted and converted/copied
    from the current class to the target class as follows:  A new record
    is created in the target class for all features in the select set,
    the records in the source class for all read-write features in the
    select set are deleted depending on the **Delete original feature**
    option setting, and all open windows and queries displaying the
    target class are updated.

    If **Display Properties dialog for new features** is turned on, or
    if the target class contains attribute fields for which values
    cannot be automatically calculated, the **Properties** dialog box is
    displayed for each feature.  Type the required attribute values, and
    click **OK** to process the next feature.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the select set
    contains features of the same geometry type but which belong to
    different feature classes, the **Properties** dialog box updates
    with the attribute values of the next feature.  Type the required
    attribute values, and click **OK** to process the next feature.

    If **Copy values from matching attributes** is turned on (the
    default), the values of those attributes (present in source and
    destination) that satisfy the matching criteria, are copied to the
    destination feature.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If you cancel out of the **Properties** dialog box after entering
  changes, you must specify whether all changes or only the current
  changes will be discarded.  If you choose to discard the current
  changes, the current change is discarded, and the command continues to
  the next feature in the select set. **Discard All** discards all
  subsequent changes and exits the command.  Changes made up to the
  point of the **Discard All** command are still in effect.
- The feature class of one or more features in a select set may be
  changed. If there are multiple features in a select set, they will all
  be converted when a new feature class is chosen from the **Change
  Feature Class** dialog box.
- If a target feature class contains required values that cannot be
  automatically calculated, the **Properties** dialog box will appear
  for all features to be converted.
- All features in the select set must have geometry type that is
  compatible with the target feature class.
- When converting a feature to a new feature class, if the new feature
  class is not on the legend, the converted feature will not be
  displayed until you add the legend entry because the legend controls
  what is displayed in the map window. Setting the **Automatically add
  legend entries** option on the **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_3
  .jumptemplate target="_self"}** tab of the **Options** dialog box will
  automatically add a legend entry for the feature class or will turn
  the display mode on when it is turned off on an existing entry. This
  option is set by default.

+-------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                      |
|                                                                               |
| [Editing Feature Geometry](131580.htm){target="_self"}                        |
|                                                                               |
| [Using Construction Aids in GeoMedia Professional and GeoMedia                |
| Advantage](using_construction_aids.htm){target="_self"}                       |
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
| [Undoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](undoing_placement_and_editing_mo_1.htm){target="_self"}   |
|                                                                               |
| [Redoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](redoing_placement_and_editing_mo.htm){target="_self"}     |
|                                                                               |
| [Setting the Default Height in GeoMedia                                       |
| Professional](setting_the_default_height.htm){target="_self"}                 |
+-------------------------------------------------------------------------------+
