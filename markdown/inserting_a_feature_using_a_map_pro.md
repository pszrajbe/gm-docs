##### Inserting a Feature Using a Map Window {#t443903 .heading5}

**Insert Feature** allows you to insert a
[feature](javascript:toggleInline('130859') "feature"){#h130859
.expandinginlinetemplate target="_self"}[ A geographic entity that is
represented on a map by geometry and defined by nongraphic attributes in
the database. A single instance of a feature within a feature
class.]{#d130859 .expandinginline style="display:none"} for a [feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
into a
[read-write](javascript:toggleInline('130932') "read-write"){#h130932
.expandinginlinetemplate target="_self"}[ A warehouse connection that
allows you to view, analyze, and change the data.]{#d130932
.expandinginline style="display:none"}
[warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
.expandinginlinetemplate target="_self"}[ Source of geographic data for
the software.]{#d130799 .expandinginline style="display:none"} using a
[map window](javascript:toggleInline('130837') "map window"){#h130837
.expandinginlinetemplate target="_self"}[ The window in which you view
feature geometries, images and labels, as well as the North arrow, scale
bar, and legend.]{#d130837 .expandinginline style="display:none"}. You
may optionally enter the feature's
[attributes](javascript:toggleInline('130934') "attribute"){#h130934
.expandinginlinetemplate target="_self"}[ A column or field in a
database table; nongraphic information stored in a table and linked to a
feature.]{#d130934 .expandinginline style="display:none"}, which will
also be written to the warehouse. The feature class must have been
previously created, but if it has not been added to the legend of the
active window before you insert a feature, it is automatically added.
You must have a read-write warehouse connection to use this command.\
 \
You access this command in the three GeoMedia tiers as follows:

- **Home \> Edit \> Insert \> Insert Feature** or **Vector \> Feature \>
  Insert \> Insert Feature** (GeoMedia Professional)
- **Vector \> Feature \> Insert Feature** (GeoMedia Advantage and
  GeoMedia Essentials)

You can also insert a feature using a [data
window](javascript:toggleInline('130868') "data window"){#h130868
.expandinginlinetemplate target="_self"}[ A formatted view of the
nongraphic attributes of features, divided vertically by columns and
horizontally by rows.]{#d130868 .expandinginline style="display:none"}
by typing its attribute information into a new row. You can then use
**Vector \> Geometry \> Edit \> Continue** in GeoMedia
Professional/**Vector \> Geometry \>** **Continue** in GeoMedia
Advantage and GeoMedia Essentials to place geometry in the map window.
See [Inserting a Feature using a Data
Window](inserting_a_feature_using_a_data.htm "Inserting a Feature using a Data Window"){#h130936
.jumptemplate target="_self"} and [Adding and Continuing Feature
Geometry](adding_and_continuing_feature_gepro.htm "Adding and Continuing Feature Geometry in GeoMedia Professional and GeoMedia Advantage"){#h130940
.jumptemplate target="_self"} for more information.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
The following section and links applies only to GeoMedia Professional
and GeoMedia Advantage.\
 \
**Insert Feature** allows you to place features from point, linear,
area, or compound feature classes. You can place arcs, polylines,
polygons, composite polygons or polylines, and areas with holes, as well
as features made up of multiple
[discontiguous](javascript:toggleInline('131127') "discontiguous geometry"){#h131127
.expandinginlinetemplate target="_self"}[ A feature that is made up of
multiple unconnected geometries. For example, the state of Hawaii is a
single feature made up of several area geometries.]{#d131127
.expandinginline style="display:none"} geometry, and you can use any
placement mode or stream digitizing.\
 \
When digitizing in, you can use construction aids to construct a
geometry by a specific method and then return the constructed geometry
to the command.  For more information on each construction aid, see the
[Using Construction
Aids](using_construction_aids.htm "Using Construction Aids in GeoMedia Professional and GeoMedia Advantage"){#h130942
.jumptemplate target="_self"} topic.  Available construction aids as
well as some other shortcut commands can be selected from the **[Insert
Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
.jumptemplate target="_self"}** [right-click
menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_2
.jumptemplate target="_self"}.

See the following topics for more information on **Insert Feature**:

- [To Insert a
  Feature](to_insert_a_feature.htm "To Insert a Feature"){#h131131
  .jumptemplate target="_self"}
- [To Insert a
  Rectangle](to_insert_a_rectangle.htm "To Insert a Rectangle"){#h131199
  .jumptemplate target="_self"}
- [To Insert an Arc by
  Center](to_insert_an_arc_by_center.htm "To Insert an Arc by Center"){#h131201
  .jumptemplate target="_self"}
- [To Insert a Feature from a Compound Feature
  Class](to_insert_a_feature_from_a_compo.htm "To Insert a Feature from a Compound Feature Class"){#h131203
  .jumptemplate target="_self"}
- [To Insert a Feature Using Snap and
  Break](to_insert_a_feature_using_snap_a.htm "To Insert a Feature Using Snap and Break"){#h131205
  .jumptemplate target="_self"}
- [To Insert a Composite Feature with Arcs and Angle
  Polylines](to_insert_a_composite_feature_wi.htm "To Insert a Composite Feature with Arcs and Angle Polylines"){#h131171
  .jumptemplate target="_self"}

``` preformatted-small
```

![exclamation_point_icon](769380.png){#f769380_1
.embeddedgiffiletemplate height="32" width="32" vspace="0" hspace="0"
align="bottom" border="0"} The following two workflows apply only to
GeoMedia.

To Insert a Feature

1.  Activate the map window in which you want to insert a feature.
2.  Click **Home \> Edit \> Insert \> Insert Feature**.
3.  On the **[Feature
    Placement](feature_placement_dockable_contr.htm "Feature Placement Dockable Control"){#h131183
    .jumptemplate target="_self"}** dockable control, select the class
    of the feature you want to insert.
4.  In the map window, do one of the following:
    - If the feature is a
      [point](javascript:toggleInline('131091') "point geometry"){#h131091
      .expandinginlinetemplate target="_self"}[ A single dot on a map
      that represents the location of a feature.]{#d131091
      .expandinginline style="display:none"} feature, click the point
      where you want to place the feature.
    - If the feature is a
      [linear](javascript:toggleInline('130914') "linear geometry"){#h130914
      .expandinginlinetemplate target="_self"}[ A line on a map that
      represents the location of a feature.]{#d130914 .expandinginline
      style="display:none"} feature, click the first point, continue
      placing points, and then double click to complete placement (the
      double click does not place a point).
    - If the feature is an
      [area](161982.htm#o131094 "area geometry"){#h131093 .jumptemplate
      target="_self"} feature, click the first point, continue placing
      points, and then double click to complete placement (the double
      click does not place a point).
5.  On the **Properties** dialog box, specify any desired values on the
    **Attributes** tab.
6.  Click **OK**.

``` preformatted-small
```

To Insert a Compound Feature

1.  Activate the map window in which you want to insert a feature.
2.  Create a new
    [compound](javascript:toggleInline('131191') "compound geometry"){#h131191
    .expandinginlinetemplate target="_self"}[ A combination of point,
    linear, and/or area geometry within the feature class or within a
    single feature. ]{#d131191 .expandinginline style="display:none"}
    feature using the **[Feature Class
    Definition](working_with_feature_classes_gmp.htm "Working with Feature Classes"){#h131193
    .jumptemplate target="_self"}** command.
3.  Add the new feature class legend entry to the active windows.
4.  Click **Home \> Edit \> Insert \> Insert Feature**.
5.  On the **[Feature
    Placement](feature_placement_dockable_contr.htm "Feature Placement Dockable Control"){#h131183_2
    .jumptemplate target="_self"}** dockable control, select the class
    of the feature you want to insert.
6.  Select the geometry type to be placed (point, line, or area).
7.  In the map window, do one of the following:
    - If the feature is a
      [point](javascript:toggleInline('131091_2') "point geometry"){#h131091_2
      .expandinginlinetemplate target="_self"}[ A single dot on a map
      that represents the location of a feature.]{#d131091_2
      .expandinginline style="display:none"} feature, click the point
      where you want to place the feature.
    - If the feature is a
      [linear](javascript:toggleInline('130914_2') "linear geometry"){#h130914_2
      .expandinginlinetemplate target="_self"}[ A line on a map that
      represents the location of a feature.]{#d130914_2 .expandinginline
      style="display:none"} feature, click the first point, continue
      placing points, and then double click to complete placement (the
      double click does not place a point).
    - If the feature is an
      [area](161982.htm#o131094 "area geometry"){#h131093_2
      .jumptemplate target="_self"} feature, click the first point,
      continue placing points, and then double click to complete
      placement (the double click does not place a point).
8.  On the **Properties** dialog box, specify any desired values on the
    **Attributes** tab.
9.  Click **OK**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The feature is dynamically displayed as it is inserted in the map
  window. the software digitizes new feature geometry on top of existing
  features and ignores the display priority defined by the active
  [legend](javascript:toggleInline('130797') "legend"){#h130797
  .expandinginlinetemplate target="_self"}[ The interactive control
  center that determines what is displayed in the map window. Through
  the legend, you control which map objects are displayed in the map
  window and how they look.]{#d130797 .expandinginline
  style="display:none"} as you are dynamically placing the geometry.
  Once the feature is placed, it assumes the display priority that it is
  assigned in the legend. See [Changing the Display Priority of a Legend
  Entry](changing_the_display_priority_of.htm "Changing the Display Priority of a Legend Entry"){#h131185
  .jumptemplate target="_self"} for more information.
- You can use ![Application button](o441016.png){#f441016
  .hgdalloutputslinkedgeomediatemplate height="24" width="45" vspace="0"
  hspace="0" align="bottom" border="0"} **\> Options \> SmartLocate** to
  set locate tolerances for the **SmartSnap** and automatic map window
  panning parameters. See [Setting
  Options](setting_options.htm "Setting Options"){#h130882 .jumptemplate
  target="_self"} for more information.
- Features are displayed in the active highlight
  [style](javascript:toggleInline('131087') "style"){#h131087
  .expandinginlinetemplate target="_self"}[ A collection of display
  properties, such as the color, weight, pattern of a line, and so on,
  that you can apply to feature classes, queries, and thematic displays.
  The style properties available for a feature class depend on the
  geometry type of the feature class.]{#d131087 .expandinginline
  style="display:none"} defined in **Tools \> Options \> Map Display**
  as they are dynamically placed. See [Setting
  Options](setting_options.htm "Setting Options"){#h130882_2
  .jumptemplate target="_self"} for more information.
- The map window automatically pans as you digitize to the edge of the
  window area using Autopan. See [Panning a Map
  Window](panning_in_a_map_window.htm "Panning in a Map Window"){#h131155
  .jumptemplate target="_self"} for more information.
- As you digitize, new features are displayed on top of existing
  features. Once a feature is placed, it assumes the display priority
  that it is assigned in the
  [legend](javascript:toggleInline('130797_2') "legend"){#h130797_2
  .expandinginlinetemplate target="_self"}[ The interactive control
  center that determines what is displayed in the map window. Through
  the legend, you control which map objects are displayed in the map
  window and how they look.]{#d130797_2 .expandinginline
  style="display:none"} . See [Changing the Display Priority of a Legend
  Entry](changing_the_display_priority_of.htm "Changing the Display Priority of a Legend Entry"){#h131185_2
  .jumptemplate target="_self"} for more information.
- Ensure the feature class of the feature you are placing is on the
  legend or displayed in a map window. If it is not, the feature will
  not be displayed after it has been placed.
- You can perform other commands in the map window while you are placing
  feature geometry (for example, you can zoom, turn snaps on and off,
  use **Tools \> Options**, and so forth).
- An alternate way of ending a feature being digitized is to press ALT
  when placing the last point. This will end the digitizing of the
  current feature. This is similar to using double click, with the
  exception that the data point is accepted when using ALT, whereas the
  data point is ignored when using double click.
- *GeoMedia Professional and GeoMedia Advantage only:* You can snap to
  the start point of an area geometry to close the geometry and end
  digitizing without double clicking or pressing ALT + Click. Note that
  in the **Arc by Start, End, Point on Edge** placement mode, if the arc
  end point is snapped to the area geometry start point, then digitizing
  is ended when the point along the arc is entered.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- This command is available in all map windows. Dynamic displays will
  appear in all map windows.
- To place [discontiguous
  geometry](javascript:toggleInline('131127_2') "discontiguous geometry"){#h131127_2
  .expandinginlinetemplate target="_self"}[ A feature that is made up of
  multiple unconnected geometries. For example, the state of Hawaii is a
  single feature made up of several area geometries.]{#d131127_2
  .expandinginline style="display:none"} , press CTRL+Click when ending
  the current geometry, and follow the prompts to add additional
  geometry. For areas, if the additional geometry falls inside the
  original area, it will form a hole, whereas if it contains the
  original area, the original will form a hole. If it falls outside the
  original, it will be discontiguous geometry.
- When placing a linear or area feature, you can press the back arrow
  key to delete the last vertex placed.
- When creating new data, the height value is always the default height
  value specified on the **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
  .jumptemplate target="_self"}** tab of the **Options** dialog box,
  except when snapping to other features. When digitizing using
  precision key-ins, you can override the default height value by typing
  a different value in the **[Precision
  Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
  .jumptemplate target="_self"}** dockable control.
- GeoMedia Professional and GeoMedia Advantage let you enter new
  features for feature classes that have not been added to the legend;
  but because the legend controls what is displayed in the map window
  these features will not be displayed until you add the legend entry.
  Setting the **Automatically add legend entries** option on the
  **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
  .jumptemplate target="_self"}** tab of the **Options** dialog box will
  automatically add a legend entry for a feature class when it does not
  exist on the legend, or setting this option will turn on the display
  mode when it is turned off on an existing entry. This option is set by
  default.
- Precision key-ins may be used at any time instead of clicking with the
  left mouse button to place the feature. However, points generated by
  precision key-in input are snapped to existing features if the snap
  options on the **SmartSnap** group (GeoMedia Professional and GeoMedia
  Advantage) are turned on.
- When placing points oriented to an areal or linear geometry, the
  direction in which the geometry was digitized affects the placement of
  the points. Press TAB to flip the point direction back and forth.
- In GeoMedia Professional and GeoMedia Advantage, double click the left
  mouse button when the placement of a geometry is complete. You can
  also press ALT+Click, snap to the start point of an area geometry, or
  select **End Feature** on the **[Insert
  Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_3
  .jumptemplate target="_self"}** [right-click
  menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_4
  .jumptemplate target="_self"} as an alternative to using double click
  to complete the feature.
- When placing contiguous geometry for a linear or area feature, you can
  press the back arrow key to delete the last vertex placed.
- Features will be displayed in all open map and data windows that
  contain a legend entry for that feature class.
- You can terminate the current geometry by pressing ESC or in GeoMedia
  Professional and GeoMedia Advantage by selecting **Cancel Feature** on
  the right-click menu.
- You can terminate this command when geometry is not being placed by
  pressing ESC or in GeoMedia Professional and GeoMedia Advantage by
  selecting **Cancel Feature** on the right-click menu.
- When placing geometry, pressing ESC does not cancel **Insert
  Feature**.  You must select another command, such as **Select Tool**,
  to cancel the command.
- Using this command clears an existing select set or highlighted set.
- Pressing the **[![](arrowright.gif){#i130872 .expandicon
  border="0"}Select
  Tool](javascript:toggleBlock('130872') "select tool"){#h130872
  .expandingblocktemplate target="_self"}** button exits the **Insert
  Feature** command.

  ::: {#d130872 .expandingblock style="display:none"}
  A command that allows you to locate map objects and to place them in a
  select set.
  :::
- If the feature being digitized falls outside the boundary of a spatial
  filter, it will not be displayed.
- If you experience difficulty with the mechanics of digitizing and
  placing points with a mouse click, select **Start \> Control Panel \>
  All Control Panel Items**. Select the **Motion** icon, and then the
  **Pointer Options** on the **Mouse Properties** dialog box. Move the
  **Motion** speed to the slowest setting. Select the **Buttons** tab,
  and move the **Double-click speed** to the slowest setting. Click
  **OK**.
- The direction of an inserted area feature is always counterclockwise.
  If you insert an area feature with all its vertices in a clockwise
  direction, the direction is changed to counterclockwise. This is per
  the limitation on the size of a feature imposed by the SQL Server
  Spatial data server.

![exclamation_point_icon](769380.png){#f769380_2
.embeddedgiffiletemplate height="32" width="32" vspace="0" hspace="0"
align="bottom" border="0"} Once a dataset is converted to AFM, creating
feature classes in non-AFM mode is not supported for connections to
databases that do not support triggers (like Access) or for database
instances that do not have triggers enabled.

If connected in non-AFM mode to a database instance that has AFM
metadata but no AFM database triggers installed, then the AFM portion of
the metadata is not created for feature classes when using Feature Class
Definition command, etc. This can be rectified by running the Feature
Model command and adding feature classes (and attribute classes).

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Inserting Feature Geometry](131565.htm){target="_self"}              |
|                                                                       |
| [Inserting a Feature using a Data                                     |
| Window](inserting_a_feature_using_a_data.htm){target="_self"}         |
|                                                                       |
| [Inserting Traverses in GeoMedia                                      |
| Professional](inserting_traverses.htm){target="_self"}                |
|                                                                       |
| [Inserting Areas by Face (GeoMedia Professional and Advantage         |
| tiers)](inserting_areas_by_face.htm){target="_self"}                  |
|                                                                       |
| [Inserting Areas by Face Interactively (GeoMedia Professional and     |
| Advantage                                                             |
| tiers)](inserting_areas_by_face_interact.htm){target="_self"}         |
+-----------------------------------------------------------------------+
