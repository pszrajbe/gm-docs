##### Inserting Areas by Face Interactively (GeoMedia Professional and Advantage tiers) {#t131577 .heading5}

Use **Home \> Edit \> Insert \> Area by Face \> Insert Interactive Area
by Face** (GeoMedia Professional and Advantage tiers) to create an area
feature using existing linear/area features from feature classes,
categories, reference features, and queries by clicking inside a region
of closed line work. The software locates the features bounding the
region, extracts the appropriate geometry from these features, and
creates a new area feature based on the extracted geometry and the
feature class that you specify.

1.  Select the appropriate linear/area features, categories, reference
    features, and queries to place them in a select set.

2.  Select **Home \> Edit \> Insert \> Area by Face \> Insert
    Interactive Area by Face**.

3.  Specify the feature class of the area to be created from the
    drop-down list on the **[Insert Interactive Area by
    Face](insert_interactive_area_by_face_.htm "Insert Interactive Area by Face Dockable Control"){#h131578
    .jumptemplate target="_self"}** dockable control.

4.  To include holes, click the **Include holes** check box.

5.  Hover the cursor over a region bounded by features in the select
    set.

    The area highlights.

6.  Click inside the region to accept.

    The software places a new area/compound feature for the specified
    feature class.

7.  If the **Display Properties dialog for new features** option is
    selected on the **[Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** tab of the **Options** dialog box,
    verify the placement of each new feature and enter attributes for
    the feature if appropriate. (The **Properties** dialog box will
    appear if user input is required for the new feature being created,
    regardless of the option setting.)

    -OR-

    If the **Display Properties dialog for new features** option is not
    selected and no user input is required for the new feature being
    created, the area feature is placed immediately.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- You must place component features in a select set to enable the
  **Insert Interactive Area by Face** command.
- The options to ignore or include holes are persisted for the current
  session only.
- The feature classes for the new area are restricted to a list of
  area/compound feature classes in writable warehouse connections.
- An area feature for a particular closed region in the select set is
  created only if its set of component geometry forms a polygon. No gaps
  in the set of component geometry are closed.
- Only linear/area features in the current select set are considered as
  possible components for the construction of new area features.
- **Insert Interactive Area by Face** uses topology to calculate the are
  features from the bounding linework. To ensure there are not
  topological problems, such as loops or kickbacks, it is recommended
  that you run **Validate Geometry** on the component features. This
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
| [Inserting Areas by Face (GeoMedia Professional and Advantage         |
| tiers)](inserting_areas_by_face.htm){target="_self"}                  |
+-----------------------------------------------------------------------+
