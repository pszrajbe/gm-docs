###### Editing Feature Geometry in GeoMedia Professional and GeoMedia Advantage {#t131594 .heading6}

Use **Edit Geometry** (GeoMedia Professional and GeoMedia Advantage) to
delete, insert, or move individual or multiple vertices on a
[feature](javascript:toggleInline('130859') "feature"){#h130859
.expandinginlinetemplate target="_self"}[ A geographic entity that is
represented on a map by geometry and defined by nongraphic attributes in
the database. A single instance of a feature within a feature
class.]{#d130859 .expandinginline style="display:none"}. You can select
[map objects](javascript:toggleInline('130900') "map object"){#h130900
.expandinginlinetemplate target="_self"}[ Features, labels, and images
that appear in a map window.]{#d130900 .expandinginline
style="display:none"} in a [map
window](javascript:toggleInline('130837') "map window"){#h130837
.expandinginlinetemplate target="_self"}[ The window in which you view
feature geometries, images and labels, as well as the North arrow, scale
bar, and legend.]{#d130837 .expandinginline style="display:none"} that
you want to edit, select **Vector \> Geometry \> Edit**, and edit the
geometry. You can insert, move, or delete coincident geometry with a
single action. **Edit Geometry** honors coincidence, so all geometry
coincident will be edited.

**Edit Geometry** modifies existing data, so it uses the height values
of the existing geometry. Moving a vertex only affects the height and
width coordinates of the vertex.  Inserting a new vertex gets the height
value by interpolating between the height values of the two bounding
vertices.  This command also allows you to edit the height value.

When you select at least one vertex, you can use construction aids with
this command to construct a geometry by a specific method and then
return the constructed geometry to the command.  If you select multiple
vertices, the last selected vertex is used as the reference point, and
all vertices are moved by the offset defined by the reference point and
the constructed point.  For more information on each construction aid,
see [Using Construction
Aids](using_construction_aids.htm "Using Construction Aids in GeoMedia Professional and GeoMedia Advantage"){#h130942
.jumptemplate target="_self"}.  Available construction aids as well as
some other shortcut commands can be selected from the **[Edit
Geometry](edit_geometry_right_mouse_menu.htm "Edit Geometry Right-Click Menu"){#h131595
.jumptemplate target="_self"}** right-click menu.

When editing circles and arcs, the **[Edit
Geometry](edit_geometry_dockable_control.htm "Edit Geometry Dockable Control"){#h131600
.jumptemplate target="_self"}** dockable control lets you type a precise
new radius value. When editing arcs, the control lets you select a
parameter and type a precise parameter value.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When digitizing or editing data in
GeoMedia Professional and GeoMedia Advantage, you must ensure that the
GeoWorkspace coordinate system matches the coordinate system of the
feature class that is being edited or digitized.  Failure to do so can
result in data that contains incorrect coordinates.  GeoMedia
Professional and GeoMedia Advantage will compare the workspace
coordinate system to the coordinate system of the feature you select for
editing and will warn you if there is a mismatch (it will be up to you
to rectify the mismatch).

To Move a Vertex in a Feature Geometry

1.  Activate the [map
    window](javascript:toggleInline('130837_2') "map window"){#h130837_2
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837_2 .expandinginline
    style="display:none"} which contains the feature geometry vertex you
    want to move.

2.  Select the feature geometry.

    The geometry highlights.

3.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910') "handles"){#h130910
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910 .expandinginline style="display:none"} appear.

4.  Press and hold the left mouse button on the vertex you want to move,
    drag the cursor to where you want to move the vertex, and then
    release the left mouse button.

5.  Do one of the following:
    - Repeat Step 4 to move the vertex or other vertices.
    - Press ESC or select another command to exit the command.

``` preformatted-small
```

To Move a Vertex by Precision Keyin

1.  Activate the [map
    window](javascript:toggleInline('130837_3') "map window"){#h130837_3
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837_3 .expandinginline
    style="display:none"} which contains the feature geometry vertex you
    want to move.

2.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910_2') "handles"){#h130910_2
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910_2 .expandinginline style="display:none"} appear.

3.  Select a vertex.

4.  Using the **[Precision
    Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
    .jumptemplate target="_self"}** dockable control, type the
    coordinates of the new location to move the selected vertex; then
    press ENTER.

5.  Repeat Steps 3 and 4 until the appropriate edits have been made.

``` preformatted-small
```

To Move a Vertex in Coincident Geometry

1.  Activate the [map
    window](javascript:toggleInline('130837_4') "map window"){#h130837_4
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837_4 .expandinginline
    style="display:none"} which contains the feature geometry vertex you
    want to move.

2.  Using ![Application button](o441016.png){#f441016
    .hgdalloutputslinkedgeomediatemplate height="24" width="45"
    vspace="0" hspace="0" align="bottom" border="0"} **\> Options**,
    select the **Maintain coincidence** option on the **[Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** tab of the **Options** dialog.

3.  Select the feature geometry.

    The geometry highlights.

4.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910_3') "handles"){#h130910_3
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910_3 .expandinginline style="display:none"} appear.

5.  Press and hold the left mouse button on the vertex you want to move,
    drag the cursor to where you want to move the vertex, and then
    release the left mouse button.

    The vertex is moved, and if a coincident vertex exists, it is
    modified also.

6.  Do one of the following:
    - Repeat Step 4 to move the vertex or other vertices.
    - Press ESC or select another command to exit the command.

``` preformatted-small
```

To Insert a New Vertex in a Feature Geometry

1.  Activate the [map
    window](javascript:toggleInline('130837_5') "map window"){#h130837_5
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837_5 .expandinginline
    style="display:none"} which contains the feature geometry in which
    you want to insert a new vertex.

2.  Select the feature geometry.

    The geometry highlights.

3.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910_4') "handles"){#h130910_4
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910_4 .expandinginline style="display:none"} appear.

4.  Press the left mouse button where you want to add a new vertex.

    A new vertex is placed in the existing geometry. If the **Maintain
    coincidence** option is selected, a vertex is also inserted in all
    locatable features coincident at the insertion point.

5.  Do one of the following:
    - Repeat Step 4 to place additional vertices.
    - Press ESC or select another command to exit the command.

``` preformatted-small
```

To Edit Geometry using Snap and Break

1.  Activate the [map
    window](javascript:toggleInline('130837_6') "map window"){#h130837_6
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837_6 .expandinginline
    style="display:none"} which contains the feature geometry in which
    you want to insert a new vertex.

2.  Also on the **Placement and Editing** tab, check the **Break linear
    features** check box.

3.  Select the feature geometry.

    The geometry highlights.

4.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910_5') "handles"){#h130910_5
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910_5 .expandinginline style="display:none"} appear.

5.  Select an end point vertex and move it so that it snaps to another
    feature.

    The features are split into two, and the **Properties** dialog
    appears containing attributes for the new feature that were copied
    from the original feature (except for unique values and
    autonumbers).

6.  Enter attribute information where appropriate; then click **OK**.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The break operation only takes place when the vertex being edited is
  of the type End point.
- If the feature being broken has attribute values that are required,
  the **Properties** dialog box is displayed regardless of whether or
  not the **Display Properties dialog for new features** option on the
  **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920_2
  .jumptemplate target="_self"}** tab has been selected. If the feature
  does not have required values, the **Properties** dialog box will only
  open if the display properties setting is selected.
- Area features cannot be broken.

To Edit Vertex Height

1.  Activate the [map
    window](javascript:toggleInline('130837_7') "map window"){#h130837_7
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837_7 .expandinginline
    style="display:none"} which contains the vertex you want to edit.

2.  Select the feature geometry.

3.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910_6') "handles"){#h130910_6
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910_6 .expandinginline style="display:none"} appear.

4.  Select one or more vertices whose height you want to change.

5.  Right click to open the right-click menu.

6.  Select **Edit Height**.

    If you selected a single vertex, the field displays the current Z
    value. If you selected multiple vertices, the field is blank unless
    all vertices have the same height.

7.  Type the new value in the **Height** field of the **[Edit
    Height](edit_height_dialog_box.htm "Edit Height Dialog Box"){#h131598
    .jumptemplate target="_self"}** dialog.

8.  Click **OK** to update the coordinates of the selected vertices.

``` preformatted-small
```

To Delete a Vertex in a Feature Geometry

1.  Activate the [map
    window](javascript:toggleInline('130837_8') "map window"){#h130837_8
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837_8 .expandinginline
    style="display:none"} which contains the feature geometry vertex you
    want to delete.

2.  Select the feature geometry.

    The geometry highlights.

3.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910_7') "handles"){#h130910_7
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910_7 .expandinginline style="display:none"} appear.

4.  Select one or more vertices.

5.  Right click to open the right-click menu.

6.  Select **Delete Vertex**.

    A confirmation dialog appears if the **Confirm deletions** check box
    is selected in **Tools \> Options \> General**.

7.  Do one of the following:
    - Repeat Steps 4 and 5 to delete the next vertex.
    - Press ESC or select another command to exit the command.

``` preformatted-small
```

To Edit a Circle Geometry

1.  Select a feature that contains a circle.

2.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910_8') "handles"){#h130910_8
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910_8 .expandinginline style="display:none"} appear.

3.  Select one of the handles.

4.  Drag a handle to edit the circle.

5.  Click the **Lock** button on the **[Edit
    Geometry](edit_geometry_dockable_control.htm "Edit Geometry Dockable Control"){#h131600_2
    .jumptemplate target="_self"}** dockable control.

6.  Type a radius value and press Enter.

7.  Click **Lock** again.

8.  Select a handle; then right click and select **Select All** from the
    right-click menu.

9.  Hold the Ctrl key and drag a handle to move the circle.

10. Right click and select **Edit Height** from the right-click menu.

11. Type a new height value; then click **OK**.

12. Press Esc to exit the command.

``` preformatted-small
```

To Edit an Arc Geometry

1.  Select a feature that contains an arc.

2.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910_9') "handles"){#h130910_9
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910_9 .expandinginline style="display:none"} appear.

3.  Select a handle on the arc.

4.  Click  the **Lock** button on the **[Edit
    Geometry](edit_geometry_dockable_control.htm "Edit Geometry Dockable Control"){#h131600_3
    .jumptemplate target="_self"}** dockable control.

5.  Select a parameter from the drop-down list.

6.  Drag the selected handle.

    The arc is modified while keeping the selected parameter value
    locked.

7.  Type a new value for the parameter.

    The arc is modified according to the new parameter value.

8.  Right click and select **Undo Edit Arc** from the right-click menu.

    All vertices are unselected and the changes are undone.

9.  Right click and select **Redo Edit Arc** from the right-click menu
    to redo the changes.

10. Press ESC to exit the command.

``` preformatted-small
```

Moving a Vertex Using Construction Aids

1.  Select a feature.

2.  Select **Vector \> Geometry \> Edit**.

    [Handles](javascript:toggleInline('130910_10') "handles"){#h130910_10
    .expandinginlinetemplate target="_self"}[ Small squares that appear
    on features in a select set when you pick certain commands, such as
    **Edit \> Rotate**. You click and drag the handles to manipulate the
    geometry.]{#d130910_10 .expandinginline style="display:none"}
    appear.

3.  Click to select a vertex.

4.  Right click to bring open the right-click menu.

5.  Select the **X and Y** construction aid.

6.  Type the X and Y values.

    A dynamic point is displayed at the location entered.

7.  Click in the map window or press Enter to accept.

    The dynamic point disappears from the map window.  The construction
    aid ends and returns the point to the command.  The selected vertex
    is moved to the new location and control is returned to the **Edit
    Geometry** command.

8.  Press ESC to exit the command.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- You can select multiple geometry vertices of a single feature to edit.
- You can undo the last edit performed and redo the last undone edit
  without exiting the command by selecting **Undo** and **Redo**,
  respectively, from the right-click menu. However, you can only
  undo/redo changes made by this command.
- Multiple geometry vertices of a single feature can be moved or deleted
  at the same time. Select the multiple vertices by pressing and holding
  CTRL and then by clicking the left mouse button to add a vertex to the
  select set. Right click and select **Delete Vertex** to delete the
  selected vertices. To move the vertices, press and do not release
  CTRL, press or hold the left mouse button on one of the selected
  vertices, drag the cursor to where you want to move the vertex, and
  then release the left mouse button.
- You can select an entire subgeometry of a feature for edit by
  selecting a single vertex on the geometry and pressing CTRL+A, or by
  selecting **Select All** from the right-click menu.  All the vertices
  will be selected. In this way, you can quickly select for moving or
  deleting an entire feature, a single discontiguous geometry of a
  feature, or a hole geometry.
- A range of vertices may be selected for moving or deleting by
  selecting a vertex on the geometry, pressing SHIFT, and selecting the
  second vertex. All vertices between the two selected vertices will be
  automatically selected.
- When selecting a range of vertices on an area, the vertices chosen
  between the start and end points are determined by the direction at
  which the area was originally placed and the location of the start and
  end points; that is, you can control the direction of the range by the
  selection of the start and end points. If the vertices you want were
  not selected after choosing the start and end points, reselect the
  range again, swapping the order of selection of the start and end
  points.
- When modifying existing data, the Z value you receive is always the Z
  value of the existing data. Moving a vertex only affects the X and Y
  coordinates of the vertex. When inserting a new vertex, you receive
  the Z value interpolated between the Z values of the two bounding
  vertices.
- Some geometry edits result in the restructuring of the geometric
  definition of the feature stored in the underlying database. When
  these types of edits occur during the Edit Geometry operation, the
  Select Set is cleared, requiring the user to reselect feature vertices
  to continue the Edit Geometry operation.
- You must have a read-write warehouse connection to use this command.
- This command will not edit images.
- You can terminate this command at any time by pressing ESC.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Editing Feature                                                      |
| Geometry](editing_feature_geometry_gmp.htm){target="_self"}           |
|                                                                       |
| [Editing Feature Geometry in GeoMedia                                 |
| Essentials](198508.htm){target="_self"}                               |
+-----------------------------------------------------------------------+
