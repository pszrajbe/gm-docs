## Editing Polygons with the Layout Select Tool {#t132094 .heading2}

**(Layout Window Only)**

The **Layout Select Tool** editing commands allow you to modify polygons
in the layout window using drag and drop.  The editing commands are
automatically started by the **Layout Select Tool** when a single
element is selected.  When multiple elements are selected, the common
edit command is started.  A right-click menu can also be assessed for
additional actions, the contents of which depends on the element type
and action being performed.  For more information on these menus, see
[Layout Select Tool Right-Click
Menus](layout_select_tool_right_mouse_menu.htm "Layout Select Tool Right-Click Menus"){#h132071
.jumptemplate target="_self"}.

Since a polygon is a closed polyline with the start and end point
coincident with the end point, the **[Edit
Polyline](editing_polylines_with_the_layout_select_tool.htm "Editing Polylines with the Layout Select Tool"){#h132081
.jumptemplate target="_self"}** command is actually used to edit a
polygon with the following differences in the workflow:

- When you drag on the start point and end point, both of the points are
  moved.
- When you remove the start point, the end point is moved to the second
  point, which is the new start point.
- When you remove the end point, the start point is moved to the new end
  point.
- You cannot remove points when the number of points is four.
- **Drop Polyline** on the right-click menu is not enabled.

To differentiate between a polyline and a polygon, **Edit Polyline**
checks the start point and end point of the polyline.  A polyline can be
converted into a polygon by moving the end point or start point to be
coincident of each other; however, it is not possible to convert a
polygon into a polyline using the **Edit Polyline** command.

1.  Select a polygon in the layout window.

    Handles appear associated with each vertex.

2.  With the cursor on a handle, press and hold the left mouse button to
    drag a handle and to move the vertex.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- You can right click on the polygon to bring up the **Editing**
  right-click menu, which allows you to cut, copy, paste, change display
  order, view or edit the properties of the element, or insert or delete
  a vertex.  When you right click on a vertex, only **Delete Vertex** is
  enabled on the right-click menu, and you can select the command to
  delete the vertex you had clicked.  When you click on a point on the
  polygon where there is no vertex, **Insert Vertex** is enabled to
  allow you to insert a vertex in the polygon at the point clicked.
- Pressing ESC while dragging on any part of the graphic element will
  make the element go back to its original state.
- Dragging the element other than by a handle moves the element.  If the
  CTRL key is held down during the move, a new copy will be created.  
- Dragging the element by the handle alters (or edits) the geometry of
  the element.  If the CTRL key is held down while you attempt to drag a
  handle, a copy will occur instead of a move.
- The layout graphic association lines and glyphs will be shown on mouse
  move for all editing commands.
- Modifications can be undone and redone with the **Undo/Redo**
  commands.
- Right clicking on graphic elements will bring up the **Editing**
  right-click menu.  See [Layout Select Tool Right-Click
  Menus](layout_select_tool_right_mouse_menu.htm "Layout Select Tool Right-Click Menus"){#h132071_2
  .jumptemplate target="_self"} for more information.
- CTRL-C, CTRL-V, and CTRL-X are supported for the copy, paste, and cut
  operations.
- The Delete key is supported for deleting a selected element.
