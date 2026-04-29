##### Inserting Areas by Face (GeoMedia Professional and Advantage tiers) {#t131570 .heading5}

Use **Insert \> Area by Face** (GeoMedia Professional and Advantage
tiers) to automatically create multiple area features using existing
linear/area features from feature classes, categories, reference
features, and queries. You can identify new area features from component
linear/area features in the current select set. The software locates the
features bounding each closed region in the select set, extracts the
appropriate geometry from these features, and then creates a new area
feature based on the extracted geometry and the feature class that you
specify.

1.  Select the appropriate linear/area features from feature classes,
    categories, reference features, and queries to place them in a
    select set.

2.  Select **Home \> Edit \> Insert \> Area by Face \> Insert Area by
    Face**.

3.  Specify the feature class of the area to be created from the
    **Feature class** drop-down list on the **[Insert Area by
    Face](insert_area_by_face_dialog_box.htm "Insert Area by Face Dialog Box"){#h131571
    .jumptemplate target="_self"}** dialog box.

4.  Specify the hole processing mode.

5.  Click **OK**.

6.  If the **Display Properties dialog for new features** option is
    selected on the **[Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** tab of the **Options** dialog box,
    verify the placement of each new feature and enter attributes for
    the feature if appropriate. (The **Properties** dialog box will
    appear if user input is required for the new feature being created,
    regardless of the option setting.)

    -OR-

    If the **Display Properties dialog for new features** option is not
    selected, verify the placement of all constructed area features
    through the confirmation dialog box.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If you cancel out of the **Properties** dialog box after entering
  changes, you must specify whether all changes will be discarded, or
  only the current changes. If you choose to discard the current
  changes, the current feature placement is discarded and the command
  continues to the next feature in the select set. **Discard All**
  discards all subsequent placements and exits the command.
- When the **Include Holes** option is turned on, holes are formed by
  feature geometries that form polygons within closed regions in the
  select set. However, nested holes and islands are not detected.
- You must place component features in a select set to enable the
  **Insert Area by Face** command.
- The feature classes for the new area are restricted to a list of
  area/compound feature classes in writable warehouse connections.
- An area feature for a particular closed region in the select set is
  created only if its set of component geometry forms a polygon. No gaps
  in the set of component geometry are closed.
- Only linear/area features in the current select set are considered as
  possible components for the construction of new area features.
- **Insert Area by Face** uses topology to calculate the area features
  from the bounding linework. To ensure there are no topological
  problems, such as loops or kickbacks, it is recommended that you run
  the **Validate Geometry** command on the component features. This
  ensures that the area features are constructed as intended. It is not
  necessary for the input linework to have vertices at intersections.
- Any original linear/area feature that is used as a component of a new
  area feature is preserved. You must manually delete the component
  feature if appropriate.
- The Z value you receive is the height value of the original features
  in the select set.
- GeoMedia lets you enter new features for feature classes that have not
  been added to the legend; but because the legend controls what is
  displayed in the map window these features will not be displayed until
  you add the legend entry. Setting the **Automatically add legend
  entries** option on the **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
  .jumptemplate target="_self"}** tab of the **Options** dialog box will
  automatically add a legend entry for a feature class when it does not
  exist on the legend, or setting this option will turn on the display
  mode when it is turned off on an existing entry. This option is set by
  default.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Inserting Feature Geometry](131565.htm){target="_self"}              |
|                                                                       |
| [Inserting a Feature Using a Map                                      |
| Window](inserting_a_feature_using_a_map_pro.htm){target="_self"}      |
|                                                                       |
| [Inserting a Feature using a Data                                     |
| Window](inserting_a_feature_using_a_data.htm){target="_self"}         |
|                                                                       |
| [Inserting Traverses in GeoMedia                                      |
| Professional](inserting_traverses.htm){target="_self"}                |
|                                                                       |
| [Inserting Areas by Face Interactively (GeoMedia Professional and     |
| Advantage                                                             |
| tiers)](inserting_areas_by_face_interact.htm){target="_self"}         |
+-----------------------------------------------------------------------+
