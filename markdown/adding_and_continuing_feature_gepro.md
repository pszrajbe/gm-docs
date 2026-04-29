###### Adding and Continuing Feature Geometry in GeoMedia Professional and GeoMedia Advantage {#t130941 .heading6}

**Continue** **Geometry** (GeoMedia Professional and GeoMedia Advantage)
lets you add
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
the software.]{#d130799 .expandinginline style="display:none"} . If the
[feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
is from a writable warehouse, geometry can be added to null geometry
features using **Continue Geometry**.\
 \
You can use any of the available construction aids to assist in
digitizing by clicking the right mouse button and selecting the
appropriate construction aid from the right-click menu.  For more
information on each construction aid and for example workflows of how
each is used, see the [Using Construction
Aids](using_construction_aids.htm "Using Construction Aids in GeoMedia Professional and GeoMedia Advantage"){#h130942
.jumptemplate target="_self"} in GeoMedia Professional and GeoMedia
Advantage topic.\
\
![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The software supports features consisting of
  [discontiguous](javascript:toggleInline('131127') "discontiguous geometry"){#h131127
  .expandinginlinetemplate target="_self"}[ A feature that is made up of
  multiple unconnected geometries. For example, the state of Hawaii is a
  single feature made up of several area geometries.]{#d131127
  .expandinginline style="display:none"} geometry, which is usually
  unconnected pieces of geometry that form a single feature, for example
  the islands of Hawaii. **Continue Geometry** places discontiguous
  geometry, as well as holes, in area features. When continuing linear
  features, you can snap to an end point of the feature and it will be a
  continuation (single geometry). If you do not snap to the end point,
  the feature will be discontiguous.
- With the **Use existing geometry when digitizing** option selected on
  the [Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
  .jumptemplate target="_self"} tab, you can snap to existing features
  and copy all or portions of existing geometries to the geometry that
  you are digitizing. (This option is ignored when digitizing in an arc
  or angle placement mode.)
- With the **Offset** construction aid, you can digitize at an offset
  from a selected feature. The offset distance is specified in the
  **Offset Distance** text box.
- **Continue Geometry** honors the **Maintain coincidence**, **Break
  linear features**, and **Display Properties dialog for new features**
  options on the **Placement and Editing** tab.
- When digitizing or editing data in GeoMedia Professional and GeoMedia
  Advantage, you must ensure that the GeoWorkspace coordinate system
  matches the coordinate system of the feature class being edited or
  digitized.  Failure to do so can result in data that contains
  incorrect coordinates.  GeoMedia Professional and GeoMedia Advantage
  will compare the workspace coordinate system to the coordinate system
  of the feature you select for editing and will warn you if there is a
  mismatch (it will be up to you to rectify the mismatch).
- You can enable or disable self snapping during placement by checking
  or unchecking **Allow Snap to Same Feature** on the **Continue
  Geometry** right-click menu.
- When editing a significantly complex geometry, such as a line or area
  feature with a very large number of vertices, intersection snaps can
  degrade performance. To avoid performance issues when editing the
  geometry of such features, an operating system registry value can be
  defined in the product keys to turn off snaps that otherwise are
  automatically turned on by the software. Within the registry, locate
  the entry at *HKEY_CURRENT_USER/Software/Intergraph/GeoMedia
  Professional/15.00/PreferenceSet/PerformIntersectionSnap*, and then
  change the value from 1 to 0 (version number is dependent on your
  current product version). This value controls whether **Intersection
  Snap** is used when selecting a vertex to edit. If the value is \"0\",
  then when selecting the vertex to edit, **Intersection Snap** will not
  be employed. To further improve performance you may also turn off the
  intersection snap from the **Vector \>** **SmartSnap** group (GeoMedia
  Professional and GeoMedia Advantage).

To Continue the Geometry of a Feature with Existing Geometry

1.  Activate the map or data window that contains the feature you want
    to continue.
2.  Select the feature. Specify which feature to use with the **Pick
    Quick** dialog box, if necessary. See [Using Pick Quick to Select
    Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173
    .jumptemplate target="_self"} for more information.
3.  If you selected the feature using a data window, click the titlebar
    of a map window.
4.  Select **Edit \> Geometry \> Continue**.
5.  Click the left mouse button to place another point of the existing
    feature geometry.
6.  Continue clicking the left mouse button to place points. Complete
    the feature with a double click. (You may also select **End
    Feature** on the [Continue Geometry right-click
    menu](continue_geometry_right_mouse_me.htm "Continue Geometry Right-Click Menu"){#h131177
    .jumptemplate target="_self"}.)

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

4.  Select **Edit \> Geometry \> Continue**.

5.  Click the left mouse button to place the feature.

To Digitize the Geometry of a Feature Using Snap and Break

1.  Activate the map or data window that contains the linear feature you
    want to continue.

2.  Select the linear feature. Specify which feature to use with the
    **Pick Quick** dialog box, if necessary. See [Using Pick Quick to
    Select Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173_2
    .jumptemplate target="_self"} for more information.

3.  With the map window activated, click **Edit \> Geometry \>
    Continue**.

4.  Select **Tools \> Options**, and on the [Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
    .jumptemplate target="_self"} tab, select the **Break linear
    features** check box.

5.  Also on the **Placement and Editing** tab, select the **Display
    Properties dialog for new features** check box; then click **OK**.
    (Optional)

6.  Click the left mouse button to place the first point of the feature.

7.  Click the left mouse button to snap to a linear feature.

    The linear feature snapped to by the digitized feature is split into
    two features and the attributes of the original feature are copied
    to the new feature. The **Properties** dialog box opens displaying
    the attributes for the new feature.

8.  Enter attribute values as necessary for the new feature.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}The **Properties**
    dialog box will appear regardless of the setting on the **Placement
    and Editing** tab if the feature being broken has required attribute
    values.

9.  Click **OK**.

To Add Geometry to a Compound Feature

1.  Activate the map window that contains the compound feature you want
    to continue.
2.  Select the compound feature. Specify which feature to use with the
    **Pick Quick** dialog box, if necessary. See [Using Pick Quick to
    Select Map
    Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173_3
    .jumptemplate target="_self"} for more information.
3.  Select **Edit \> Geometry \> Continue**.
4.  Select the geometry type you want to add (point, line, or area).
5.  Digitize the feature. See the operating steps for linear, point, and
    area features for information on adding geometry to these feature
    types.

To Continue Geometry Using Arcs, Composites, and Angle Polylines

1.  Select a feature from a read-write warehouse.

2.  Click **Edit \> Geometry \> Continue**.

    The [Feature
    Placement](feature_placement_dockable_contrpro.htm "Feature Placement Dockable Control"){#h131123
    .jumptemplate target="_self"} dockable control displays the geometry
    type of the selected feature.

3.  When in line or area mode, select the placement mode for the
    geometry to be placed.

    -OR-

    In the map window, do one of the following:

    In **Point by Point** mode, enter each point of the polyline. If you
    want to extend an arc, line, polyline, or composite polyline
    geometry, place the first point on the last point of the geometry
    being extended.

    In an arc placement mode, enter the arc point in the appropriate
    order. If you want to extend an arc, line, polyline, or composite
    polyline geometry, place the first arc point on the last point of
    the geometry being extended. After entering the third arc point, a
    new arc will automatically be started with its first point on the
    last point of the previous arc.

    Switching between the **Point by Point** and one of the arc
    placement modes will automatically start the new geometry at the
    last point of the previous geometry.

4.  Double click to end the feature.

    In area mode, unless the end point of the area geometry is snapped
    to the start point of the area geometry, a closing line will
    automatically be placed, extending from the last point of the last
    geometry to the first point of the first geometry. This closing line
    will become the last geometry.

To Continue Geometry With the Use Existing Geometry Construction Aid

1.  Activate the map window that contains the feature you want to
    continue.

2.  Select a feature to be added to.

3.  Select **Edit \> Geometry \> Continue**.

4.  Place a point on a linear or area feature.

5.  Select the **Use Existing construction aid** from the [Continue
    Geometry right-click
    menu](continue_geometry_right_mouse_me.htm "Continue Geometry Right-Click Menu"){#h131177_2
    .jumptemplate target="_self"}.

    If the previous vertex is snapped to a single feature, that feature
    is highlighted. Go to Step 7. Otherwise, the previous vertex is
    snapped to multiple features, so the **PickQuick** dialog box is
    displayed.

6.  Select the feature whose geometry will be used.

    The selected feature is highlighted.

7.  Place the next point on the highlighted coincident feature.

    The point is constrained to the coincident feature and the geometry
    from the first point to the second point is highlighted.

8.  If the coincident geometry is an area, press the Tab key to switch
    to the path you want to use.

    The other path (from the second point to the first point) is
    highlighted.

9.  Click another point to accept the highlighted geometry.

10. Return to Step 4 or Step 5, or continue placing additional points.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The following shortcut keys can be used to select placement modes: l
  (**Point by Point**), c (**Arc by Center**), r (**Arc by Start, Point
  on Edge, End**), a (**Arc by Start, End, Point on Edge**).
- The map window automatically pans as you digitize to the edge of the
  window area using Autopan. See [Panning a Map
  Window](panning_in_a_map_window.htm "Panning in a Map Window"){#h131155
  .jumptemplate target="_self"} for more information.
- You can perform zoom commands in the map window while you are adding
  or continuing feature geometry.
- An alternate way of ending a feature being digitized is to press ALT
  when placing the last point. This will end the digitizing of the
  current feature. This is similar to using double click, with the
  exception that the data point is accepted when using ALT, whereas the
  data point is ignored when using double click.  You can also end the
  feature being digitized after placing the last point by selecting the
  shortcut key **n**.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- This command is available only when a map window is active and a
  single feature is in the select set.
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
- The height value used is always the default height value you specified
  on the Units and Formats ([Units and Formats Tab in GeoMedia
  Professional and GeoMedia
  Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
  .jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
  Essentials and GeoMedia
  Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
  .jumptemplate target="_self"}) tab, except when snapping to other
  features. In that case it takes the value at the snap point. When
  digitizing using precision key-ins, you can override the default
  height value by typing a different value in the [Precision
  Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
  .jumptemplate target="_self"}.
- When digitizing, you can back up to the previous digitized point or
  vertex by pressing the backspace key.
- You can terminate the current edit by pressing ESC.
- You can terminate this command when geometry is not being placed by
  pressing ESC.
- You cannot use **Continue Geometry** with
  [labels](javascript:toggleInline('130865') "labels"){#h130865
  .expandinginlinetemplate target="_self"}[ Text strings for display in
  a map window that you insert as features in a feature class of a
  warehouse, or output as a query in a GeoWorkspace.]{#d130865
  .expandinginline style="display:none"}.
- For a linear feature, if the first point placed is snapped to the end
  point of the geometry being continued, then the geometries will be
  merged into a contiguous linear geometry.
- To place [discontiguous
  geometry](javascript:toggleInline('131127_2') "discontiguous geometry"){#h131127_2
  .expandinginlinetemplate target="_self"}[ A feature that is made up of
  multiple unconnected geometries. For example, the state of Hawaii is a
  single feature made up of several area geometries.]{#d131127_2
  .expandinginline style="display:none"}, press CTRL+Double Click on the
  feature to complete, and follow the prompts to add additional
  geometry. Double click the left mouse button when the placement of a
  geometry is complete. You can also press CTRL when pressing ALT or
  snapping to the start point of an area geometry to end the current
  geometry as an alternative to using double click.
- When adding a hole to an area feature, if a digitized area falls
  entirely inside the boundary of the feature being continued, the
  second area will be a hole in the first. If the second area entirely
  contains the first area, the first area becomes a hole in the second
  area. If the second area falls outside the original area, it will be a
  discontiguous geometry.
- Pressing the [![](arrowright.gif){#i130872 .expandicon
  border="0"}Select
  Tool](javascript:toggleBlock('130872') "select tool"){#h130872
  .expandingblocktemplate target="_self"} button or ESC exits the
  **Continue Geometry** command.

  ::: {#d130872 .expandingblock style="display:none"}
  A command that allows you to locate map objects and to place them in a
  select set.
  :::
- If you experience difficulty with the mechanics of digitizing and
  placing points with a mouse click, select **Start \> Control Panel \>
  Mouse**. Select the **Motion** tab, and move the **Point** speed to
  the slowest setting. Select the **Button** tab, and move the
  **Double-click speed** to the slowest setting. Click **OK**.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Adding and Continuing Feature Geometry in GeoMedia                   |
| Professional](adding_and_continuing_feature_gmp.htm){target="_self"}  |
|                                                                       |
| [Adding and Continuing Feature Geometry in GeoMedia                   |
| Essentials](adding_and_continuing_feature_ge.htm){target="_self"}     |
+-----------------------------------------------------------------------+
