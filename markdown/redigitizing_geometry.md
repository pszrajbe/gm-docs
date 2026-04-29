##### Redigitizing Geometry in GeoMedia Professional and GeoMedia Advantage {#t131126 .heading5}

Use **Vector \> Geometry \> Edit \> Redigitize** (GeoMedia Professional
and GeoMedia Advantage) to delete and redraw part of a selected feature.
Any part of a linear or area feature can be deleted and redigitized as a
modification to the original feature.

**Redigitize Geometry** allows you to redigitize features from linear,
area, or compound feature classes. You can redigitize arcs, polylines,
angle polylines, composite polylines, polygons, angle polygons,
composite polygons, and areas with holes, as well as features made up of
multiple
[discontiguous](javascript:toggleInline('131127') "discontiguous geometry"){#h131127
.expandinginlinetemplate target="_self"}[ A feature that is made up of
multiple unconnected geometries. For example, the state of Hawaii is a
single feature made up of several area geometries.]{#d131127
.expandinginline style="display:none"} geometry, and you can use any
placement mode or stream digitizing.

You can use any of the available construction aids or constraints to
assist in digitizing by clicking the right-click menu and selecting the
appropriate construction aid or constraint.  For more information on
each construction aid and for example workflows of how each construction
aid is used, see the [Using Construction
Aids](using_construction_aids.htm "Using Construction Aids in GeoMedia Professional and GeoMedia Advantage"){#h130942
.jumptemplate target="_self"} topic.  For additional example workflows
using the right-click menu and the options on the **[Redigitize
Geometry](redigitize_geometry_dockable_con.htm "Redigitize Geometry Dockable Control"){#h131129
.jumptemplate target="_self"}** dockable control, see [To Insert a
Feature](to_insert_a_feature.htm "To Insert a Feature"){#h131131
.jumptemplate target="_self"}.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When digitizing or editing data in
GeoMedia Professional and GeoMedia Advantage, you must ensure that the
GeoWorkspace coordinate system matches the coordinate system of the
feature class being edited or digitized.  Failures to do so results in
data that contains incorrect coordinates.  GeoMedia Professional and
GeoMedia Advantage will compare the workspace coordinate system to the
coordinate system of the feature you select for editing and will warn
you if there is a mismatch (it will be up to you to rectify the
mismatch).

You can enable or disable self snapping during placement by checking or
unchecking **Allow Snap to Same Feature** on the **Redigitize Geometry**
right-click menu.

To Redigitize a Feature

1.  Select an areal, linear, or compound feature from a read-write
    warehouse; then select Vector \> Geometry \> Edit \> Redigitize.

    OR

    Click **Vector \> Geometry \> Edit \> Redigitize**; then select an
    areal, linear, or compound feature.  The point where you click will
    be the start point for redigitizing.

    The **[Redigitize
    Geometry](redigitize_geometry_dockable_con.htm "Redigitize Geometry Dockable Control"){#h131129_2
    .jumptemplate target="_self"}** dockable control displays the
    geometry type of the selected feature, and the selected geometry is
    highlighted.

2.  *Optional:*  Turn on at least one vector snap type from the **Vector
    \> SmartSnap** panel .

3.  If a feature was selected before you started the **Redigitize**
    command, snap to the feature to denote the start point for
    redigitizing.  (If you selected the feature after the command is
    started, the point where you clicked is the start point.)

    Dynamics are shown between the first point clicked and the position
    of the mouse cursor.

4.  Snap to the feature to denote the end point for redigitizing.

    The feature is highlighted between the start and end point.

5.  Begin placing points to redigitize from the start point to the end
    point.

    The feature is shown in dynamics as you place points.

6.  Double click or snap to the point defined in Step 4 to end.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- With the map window in focus while you are digitizing, the following
  shortcut keys can be used to select placement modes: l (Point by
  Point), c (Arc by center), r (Arc by Start, Point on edge, End), a
  (Arc by Start, End, Point on edge), o (Orthogonal).
- You can use ![Application button](o441016.png){#f441016
  .hgdalloutputslinkedgeomediatemplate height="24" width="45" vspace="0"
  hspace="0" align="bottom" border="0"} **\> Options \> SmartLocate** to
  set locate tolerances for the mouse cursor and automatic map window
  panning parameters. See [Setting Professional
  Options](setting_options.htm "Setting Options"){#h130882 .jumptemplate
  target="_self"} for more information.
- Features use the active highlight style defined in ![Application
  button](o441016.png){#f441016_1 .hgdalloutputslinkedgeomediatemplate
  height="24" width="45" vspace="0" hspace="0" align="bottom"
  border="0"} **\> Options \> Map Display** as they are dynamically
  placed. See [Setting
  Options](setting_options.htm "Setting Options"){#h130882_2
  .jumptemplate target="_self"} for more information.
- The map window automatically pans as you digitize to the edge of the
  window area using Autopan. See [Panning a Map
  Window](panning_in_a_map_window.htm "Panning in a Map Window"){#h131155
  .jumptemplate target="_self"} for more information.
- You can perform zoom commands in the map window while you are
  redigitizing feature geometry.
- An alternate way of ending a feature being digitized is to press ALT
  when placing the last point. This will end the digitizing of the
  current feature. This is similar to using double click, with the
  exception that the data point is accepted when using ALT, whereas the
  data point is ignored when using double click. You can also use the
  **[Redigitize
  Geometry](redigitize_geometry_right_mouse_.htm "Redigitize Geometry Right-Click Menu"){#h131157
  .jumptemplate target="_self"}** [right-click
  menu](redigitize_geometry_right_mouse_.htm "Redigitize Geometry Right-Click Menu"){#h131157_2
  .jumptemplate target="_self"} **End Feature** entry.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- **Redigitize Geometry** does not allow the placement of discontiguous
  geometry.
- The height value you receive is always the default height value you
  specified on the **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
  .jumptemplate target="_self"}** tab on the **Options** dialog box,
  except when snapping to other features. If the **Use default height**
  option is not selected, the value taken is the value at the snap
  point. When redigitizing using precision key-ins, you can override the
  default height value by typing a different value in the **[Precision
  Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
  .jumptemplate target="_self"}** dockable control.
- Start and end points must be on the same geometry of a discontiguous
  feature (for example, you cannot place a start point on an area
  geometry and the end point on a linear geometry).
- When **Maintain coincidence** is on, a vertex will not be inserted
  when snapping to features of the geometry type arc or line geometries.
  Instead the single arc will be replaced with a composite polyline, and
  the line geometry will be replaced with a polyline.
- Precision key-ins may be used at any time instead of clicking with
  left mouse button to redigitize the feature. However, points generated
  by precision key-in input are snapped to existing features if the snap
  options on the **Vector \>** **SmartSnap** panel are turned on.
- You can press the backspace key to delete the last vertex placed.
- You can terminate this command by pressing ESC.
- If you experience difficulty with the mechanics of digitizing and
  placing points with a mouse click, select **Start \> Control Panel \>
  Mouse**. Select the **Motion** tab, and move the **Point** speed to
  the slowest setting. Select the **Button** tab, and move the
  **Double-click speed** to the slowest setting. Click **OK**.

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
