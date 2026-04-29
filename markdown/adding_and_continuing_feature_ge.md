###### Adding and Continuing Feature Geometry in GeoMedia Essentials {#t131182 .heading6}

**Vector \> Geometry \> Continue** (GeoMedia Essentials) lets you add
[geometry](javascript:toggleInline('130938') "geometry"){#h130938
.expandinginlinetemplate target="_self"}[ The graphic representation of
a feature in the map window. Features are represented by five geometry
types: area, linear, point, compound, and graphics (labels).]{#d130938
.expandinginline style="display:none"} to existing features; for
example, extending a road or placing a hole in an area feature. It is
possible for features to have null geometry; that is, no associated
geometry. This can occur if features are added through a [data
window](javascript:toggleInline('130868') "data window"){#h130868
.expandinginlinetemplate target="_self"}[ A formatted view of the
nongraphic attributes of features, divided vertically by columns and
horizontally by rows.]{#d130868 .expandinginline style="display:none"}
by populating new rows with
[attribute](javascript:toggleInline('130934') "attribute"){#h130934
.expandinginlinetemplate target="_self"}[ A column or field in a
database table; nongraphic information stored in a table and linked to a
feature.]{#d130934 .expandinginline style="display:none"} values. It can
also be due to the condition of the data in the
[warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
.expandinginlinetemplate target="_self"}[ Source of geographic data for
the software.]{#d130799 .expandinginline style="display:none"}. If the
[feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
is from a writable warehouse, geometry can be added to null geometry
features by using **Vector \> Geometry \> Continue**.

If the feature has no geometry associated with it, you can add
contiguous or discontiguous geometry. If the feature already has
geometry, you can add contiguous or discontiguous geometry to a linear
feature, or discontiguous geometry to point or area features.

To Add Geometry to a Feature with Null Geometry

1.  Activate the [data
    window](javascript:toggleInline('130868_2') "data window"){#h130868_2
    .expandinginlinetemplate target="_self"}[ A formatted view of the
    nongraphic attributes of features, divided vertically by columns and
    horizontally by rows.]{#d130868_2 .expandinginline
    style="display:none"} that contains the point feature you want to
    continue.

2.  Select a feature.

3.  Click the titlebar of the [map
    window](javascript:toggleInline('130837') "map window"){#h130837
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837 .expandinginline
    style="display:none"} in which to place the feature.

    The map window is activated.

4.  Select **Vector \> Geometry \> Continue**.

5.  Click the left mouse button to place the feature.

To Extend the Geometry of a Linear Feature with Existing Geometry

1.  Activate the map or data window that contains the linear feature you
    want to continue.

2.  Select the linear feature. Specify which feature to use with the
    **PickQuick** dialog, if necessary. See [Using PickQuick to Select
    Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173
    .jumptemplate target="_self"} for more information.

3.  If you selected the feature using a data window, click the titlebar
    of a map window; if you selected the feature using a map window,
    continue to Step 4.

4.  Select **Vector \> Geometry \> Continue**.

5.  Place the cursor within the [![](arrowright.gif){#i130874
    .expandicon border="0"}locate
    zone](javascript:toggleBlock('130874') "locate zone"){#h130874
    .expandingblocktemplate target="_self"} of the end point of the
    line.

    ::: {#d130874 .expandingblock style="display:none"}
    The area within the circle at the tip of the cursor arrow or in the
    center of the cross-hair that defines the range within which objects
    can be located. The object highlights in the highlight color to
    indicate where it is located. When an object is located, you can
    click to select it. When selected, objects highlight in the select
    color.
    :::

    The cursor changes to and end point glyph.

6.  Click the left mouse button to indicate that you want to extend the
    existing linear geometry.

7.  Click the left mouse button to place the another point of the
    existing linear geometry.

8.  Continue clicking the left mouse button to place points.

9.  Double click the left mouse button to end the linear geometry.

###  {#section .heading3}

To Add Geometry to a Linear Feature by Adding Discontiguous Geometry

1.  Activate the map window that contains the linear feature you want to
    continue.
2.  Select the linear feature. Specify which feature to use with the
    **PickQuick** dialog, if necessary. See [Using PickQuick to Select
    Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173_2
    .jumptemplate target="_self"} for more information.
3.  Select **Vector \> Geometry \> Continue**.
4.  If the feature is a compound feature, select **Line** from the
    **[Feature
    Placement](feature_placement_dockable_contr.htm "Feature Placement Dockable Control"){#h131183
    .jumptemplate target="_self"}** dockable window.
5.  Place the line by clicking the left mouse button.
6.  Press CTRL and double click the left mouse button.
7.  Click the left mouse button to place the next point of the
    discontiguous linear geometry.
8.  Click the left mouse button to place the second point of the linear
    geometry.
9.  Continue clicking the left mouse button to place points.
10. Double click the left mouse button to end the linear geometry.

###  {#section-1 .heading3}

To Continue an Area Feature by Adding a Single Discontiguous Area
Geometry

1.  Activate the map window that contains the area feature you want to
    continue.
2.  Select the area feature. Specify which feature to use with the
    **PickQuick** dialog, if necessary. See [Using PickQuick to Select
    Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173_3
    .jumptemplate target="_self"} for more information.
3.  Select **Vector \> Geometry \> Continue**.
4.  Click the left mouse button to place the first point of the area.
5.  Click the left mouse button to place the second point of the area.
6.  Click the left mouse button to place the third point of the area.
7.  Continue clicking the left mouse button to place points.
8.  Double click the left mouse button to complete the area.

###  {#section-2 .heading3}

To Continue an Area Feature by Adding Multiple Discontiguous Area
Geometries

An example of an area feature containing multiple discontiguous area
geometries is a group of islands, such as Hawaii.

1.  Activate the map window that contains the area feature you want to
    continue.
2.  Select the area feature. Specify which feature to use with the
    **PickQuick** dialog, if necessary. See [Using PickQuick to Select
    Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173_4
    .jumptemplate target="_self"} for more information.
3.  Select **Vector \> Geometry \> Continue**.
4.  If the feature is a compound feature, select **Area** from the
    **[Feature
    Placement](feature_placement_dockable_contr.htm "Feature Placement Dockable Control"){#h131183_2
    .jumptemplate target="_self"}** dockable window.
5.  Click the left mouse button to place the points of the area.
6.  Press CTRL and double click the left mouse button to close the area.
7.  Click the left mouse button to place the first point of the next
    discontiguous geometry.
8.  Continue clicking the left mouse button to place points.
9.  Double click the left mouse button to close the area.

###  {#section-3 .heading3}

To Add a Hole to an Existing Area Feature

1.  Activate the map window that contains the area feature you want to
    continue.
2.  Select the area feature. Specify which feature to use with the
    **PickQuick** dialog, if necessary. See [Using PickQuick to Select
    Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173_5
    .jumptemplate target="_self"} for more information.
3.  Select **Vector \> Geometry \> Continue**.
4.  If the feature is a compound feature, select **Area** from the
    **[Feature
    Placement](feature_placement_dockable_contr.htm "Feature Placement Dockable Control"){#h131183_3
    .jumptemplate target="_self"}** dockable window.
5.  Click the left mouse button to place the first point of the hole.
6.  Click the left mouse button to place the second point of the hole.
7.  Click the left mouse button to place the third point of the hole.
8.  Continue clicking the left mouse button to place points.
9.  Double click the left mouse button to close the hole.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} All points for the hole must be
inside the area feature. Points outside the area feature or inside an
existing hole will not be accepted.

###  {#section-4 .heading3}

To Add Geometry to a Compound Feature

1.  Activate the map window that contains the compound feature you want
    to continue.
2.  Select the compound feature Specify which feature to use with the
    **PickQuick** dialog, if necessary. See [Using PickQuick to Select
    Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173_6
    .jumptemplate target="_self"} for more information.
3.  Select **Vector \> Geometry \> Continue**.
4.  Select the geometry type you want to add (point, line, or area).
5.  Digitize the feature. See the operating steps for linear, point, and
    area features for information on adding geometry to these feature
    types.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The map window automatically pans as you digitize to the edge of the
  window area using Autopan. See [Panning a Map
  Window](panning_in_a_map_window.htm "Panning in a Map Window"){#h131155
  .jumptemplate target="_self"} for more information.
- As you digitize, new features are displayed on top of existing
  features. Once a feature is placed, it assumes the display priority
  that it is assigned in the
  [legend](javascript:toggleInline('130797') "legend"){#h130797
  .expandinginlinetemplate target="_self"}[ The interactive control
  center that determines what is displayed in the map window. Through
  the legend, you control which map objects are displayed in the map
  window and how they look.]{#d130797 .expandinginline
  style="display:none"}. See [Changing the Display Priority of a Legend
  Entry](changing_the_display_priority_of.htm "Changing the Display Priority of a Legend Entry"){#h131185
  .jumptemplate target="_self"} for more information.
- Ensure the feature class of the feature you are placing is on the
  legend or displayed in a map window. If it is not, the feature will
  not be displayed after it has been placed.
- You can perform zoom commands in the map window while you are adding
  or continuing feature geometry.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- This command is available only when a map window is active and a
  single feature is in the [select
  set](javascript:toggleInline('131187') "select set"){#h131187
  .expandinginlinetemplate target="_self"}[ A group of map objects
  selected for simultaneous manipulation. When in a select set, map
  objects appear in another color.]{#d131187 .expandinginline
  style="display:none"}.
- You must have an open
  [connection](javascript:toggleInline('130801') "connection"){#h130801
  .expandinginlinetemplate target="_self"}[ The link between a
  GeoWorkspace and a warehouse.]{#d130801 .expandinginline
  style="display:none"} to a
  [read-write](javascript:toggleInline('130932') "read-write"){#h130932
  .expandinginlinetemplate target="_self"}[ A warehouse connection that
  allows you to view, analyze, and change the data.]{#d130932
  .expandinginline style="display:none"} [warehouse
  type](javascript:toggleInline('131179') "warehouse type"){#h131179
  .expandinginlinetemplate target="_self"}[ The type of geographic data
  contained in a warehouse; for example, Access, ARC/VIEW, CAD, and
  Oracle.]{#d131179 .expandinginline style="display:none"} to use this
  command.
- Dynamics display as a feature is placed or continued. If the [feature
  class](javascript:toggleInline('130930_2') "feature class"){#h130930_2
  .expandinginlinetemplate target="_self"}[ The classification to which
  each instance of a feature is assigned. For example, a data set
  generally consists of several feature classes, such as roads, bridges,
  schools, and churches.]{#d130930_2 .expandinginline
  style="display:none"} of the feature being continued is not on the
  legend, feature display is turned off after the feature is digitized.
- You can back up to the previous digitized point or vertex by pressing
  the back arrow key.
- You can terminate the current geometry by pressing ESC.
- You can terminate this command when geometry is not being placed by
  pressing ESC.
- You cannot use **Vector \> Geometry \> Continue** with
  [labels](javascript:toggleInline('130865') "labels"){#h130865
  .expandinginlinetemplate target="_self"}[ Text strings for display in
  a map window that you insert as features in a feature class of a
  warehouse, or output as a query in a GeoWorkspace.]{#d130865
  .expandinginline style="display:none"}.
- If an endpoint of the new linear geometry meets an endpoint of the
  original linear geometry, the geometries will be merged into a
  contiguous linear geometry.
- When placing a discontiguous linear or area feature, you can press the
  back arrow key to remove vertices of the discontiguous geometry.
- When placing an area feature, if the feature already has geometry, the
  added geometry will be discontiguous or a hole.
- When adding a hole to an area feature, if a digitized area falls
  entirely inside the boundary of the feature being continued, the
  second area will be a hole in the first. If the second area entirely
  contains the first area, the first area becomes a hole in the second
  area.
- Pressing ALT+Click can be used instead of double clicking to complete
  placement.
- Pressing the **[![](arrowright.gif){#i130872 .expandicon
  border="0"}Select
  Tool](javascript:toggleBlock('130872') "select tool"){#h130872
  .expandingblocktemplate target="_self"}** button or ESC exits the
  **Continue Geometry** command.

  ::: {#d130872 .expandingblock style="display:none"}
  A command that allows you to locate map objects and to place them in a
  select set.
  :::

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Adding and Continuing Feature Geometry in GeoMedia                   |
| Professional](adding_and_continuing_feature_gmp.htm){target="_self"}  |
|                                                                       |
| [Adding and Continuing Feature Geometry in GeoMedia Professional and  |
| GeoMedia                                                              |
| Advantage](adding_and_continuing_feature_gepro.htm){target="_self"}   |
+-----------------------------------------------------------------------+
