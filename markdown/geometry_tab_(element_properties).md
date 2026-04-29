## Geometry Tab (Element Properties) {#t132078 .heading2}

**(Layout Window Only)**

This tab, which is on the
**[Properties](element_properties_dialog_box.htm "Properties Dialog Box (Layout Window)"){#h132073
.jumptemplate target="_self"}** dialog box, and which is accessed from
the **[Layout Select
Tool](layout_select_tool_right_mouse_menu.htm "Layout Select Tool Right-Click Menus"){#h132071
.jumptemplate target="_self"}** [right-click
menu](layout_select_tool_right_mouse_menu.htm "Layout Select Tool Right-Click Menus"){#h132071_2
.jumptemplate target="_self"}, allows you to view or modify the geometry
properties of a selected graphic element in the layout window.  The
properties you will see on this tab varies depending on the type of
element that has been selected.  When this dialog box appears, all the
fields are initially populated with the properties of the currently
selected element and a graphic example is displayed.  Select one of the
following element types to view the contents of the dialog box for each
type:

- [Arc](geometry_tab_(element_properties).htm "Geometry Tab (Element Properties)"){#h132077
  .jumptemplate target="_self"}
- [Line](geometry_tab_(element_properties).htm "Geometry Tab (Element Properties)"){#h132077_2
  .jumptemplate target="_self"}
- [Polyline](geometry_tab_(element_properties).htm "Geometry Tab (Element Properties)"){#h132077_3
  .jumptemplate target="_self"}
- [Curve](geometry_tab_(element_properties).htm "Geometry Tab (Element Properties)"){#h132077_4
  .jumptemplate target="_self"}
- [Circle](geometry_tab_(element_properties).htm "Geometry Tab (Element Properties)"){#h132077_5
  .jumptemplate target="_self"}
- [Ellipse](geometry_tab_(element_properties).htm "Geometry Tab (Element Properties)"){#h132077_6
  .jumptemplate target="_self"}
- [Rectangle](geometry_tab_(element_properties).htm "Geometry Tab (Element Properties)"){#h132077_7
  .jumptemplate target="_self"}
- [Polygon](geometry_tab_(element_properties).htm "Geometry Tab (Element Properties)"){#h132077_8
  .jumptemplate target="_self"}
- [Symbol](geometry_tab_(element_properties).htm "Geometry Tab (Element Properties)"){#h132077_9
  .jumptemplate target="_self"}

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **Geometry** tab does not
display when the selected element is a group element.

### Geometry Tab Options for Arc Elements {#geometry-tab-options-for-arc-elements .heading3}

**Center X**

Sets an X value for the coordinate of the center point of the arc.

**Center Y**

Sets a Y value for the coordinate of the center point of the arc.

**Start X**

Sets an X value for the coordinate of the start point of the arc.  When
in edit mode (**Maintain size and shape when editing a property** is not
checked), this option is not enabled.

**Start Y**

Sets a Y value for the coordinate of the start point of the arc.  When
in edit mode (**Maintain size and shape when editing a property** is not
checked), this option is not enabled.

**End X**

Sets an X value for the coordinate of the end point of the arc.  When in
edit mode (**Maintain size and shape when editing a property** is not
checked), this option is not enabled.

**End Y**

Sets a Y value for the coordinate of the end point of the arc.  When in
edit mode (**Maintain size and shape when editing a property** is not
checked), this option is not enabled.

**Radius**

Sets the radius of arc elements.   When in move mode (**Maintain size
and shape when editing a property** is checked), this option is not
enabled.

**Start Angle**

Displays the angle formed by the X axis and the first point of the sweep
angle.  Zero degrees is horizontal to the X axis.  When in move mode
(**Maintain size and shape when editing a property** is checked), this
option is not enabled.

**Sweep Angle**

Sets the sweep angle.  When in move mode (**Maintain size and shape when
editing a property** is checked), this option is not enabled.

**Maintain size and shape when editing a property (Move mode)**

Check this option to select the move mode (rather than the edit mode).
 In the move mode (checked), you can only modify the position of the arc
and cannot change the arc\'s shape.  In edit mode (unchecked), you can
modify both the shape and position of the arc.  This option is available
for all elements except groups.

When in the move or edit mode, if you modify any of the center, start,
or end coordinates, the other two coordinates will be updated equally,
so the radius, start angle, and sweep angle will not change.

When in the edit mode, the following will apply:

- If you modify the radius or start angle, the center coordinates and
  sweep angle will remain the same, and the start and end coordinates
  will be updated by calculations based on the new radius and start
  angle.
- If you modify the sweep angle, the center coordinates, radius, start
  angle, and start coordinates will remain the same, and the end
  coordinates will be updated by calculation based on the new sweep
  angle.

### Geometry Tab Options for Line Elements {#geometry-tab-options-for-line-elements .heading3}

**Start X**

Sets an X value for the coordinate of the start point of the line.

**Start Y**

Sets a Y value for the coordinate of the start point of the line.

**End X**

Sets an X value for the coordinate of the end point of the line.

**End Y**

Sets a Y value for the coordinate of the end point of the line.

**Length**

Displays the length of the line.  When in move mode (**Maintain size and
shape when editing a property** is checked), this option is not enabled.

**Angle**

Sets the angle of the line.  When in move mode (**Maintain size and
shape when editing a property** is not checked), this option is enabled.

**Maintain size and shape when editing a property (Move mode)**

Check this option to select the move mode (rather than the edit mode).
 In the move mode (checked), you can only modify the position of the
line and cannot change the line\'s shape.  In edit mode (unchecked), you
can modify both the shape and position of the line.  This option is
available for all elements except groups.

When in the move mode, if you modify the start or end coordinates, the
other coordinates will be updated by calculation based on the new
coordinates, so the length and angle will remain the same.

When in the edit mode, the following will apply:

- If you modify the start or end coordinates, the other coordinates will
  remain the same, the length will be updated with the length of the new
  line with new coordinates, the other unchanged coordinates will be
  updated as two end points, and the angle will be the angle between the
  new line and a horizontal line.
- If you modify the length or angle, the start coordinates will remain
  the same, while the end coordinates will be updated by calculation
  based on the new length or new angle.

### Geometry Tab Options for Polyline Elements {#geometry-tab-options-for-polyline-elements .heading3}

**Vertices**

Lists the vertices on a selected polyline.  When you select a vertex
from the list, its X and Y values are displayed so you can edit them.

**Vertex X**

Sets the coordinates of the X vertex.

**Vertex Y**

Sets the coordinates of the Y vertex.

**Delete**

Select to delete a selected vertex.  When in move mode (**Maintain size
and shape when editing a property** is checked), this option is not
enabled.

**Maintain size and shape when editing a property (Move mode)**

Check this option to select the move mode (rather than the edit mode).
 In the move mode (checked), you can only modify the position of the
polyline and cannot change the polyline\'s shape.  In edit mode
(unchecked), you can modify both the shape and position of the polyline.
 This option is available for all elements except groups.

When in the move mode, if you modify any vertex, all other vertices will
be updated equally so the shape of the polyline will remain the same.

When in the edit mode, the following will apply:

- If you modify any vertex, only this vertex will change, and all other
  vertices will remain the same.
- If you delete any vertex, only this vertex will be deleted.
- A polyline must contain a minimum of two vertices. Therefore if there
  are only two vertices listed, neither vertex can be deleted.

### Geometry Tab Options for Curve Elements {#geometry-tab-options-for-curve-elements .heading3}

**Nodes**

Lists the nodes on a selected curve.  When you select a node from the
list, its X and Y values are displayed so you can edit them.

**Node X**

Sets a coordinate value for the X node.

**Node Y**

Sets a coordinate value for the Y node.

**Delete**

Select to delete a selected node.  When in move mode (**Maintain size
and shape when editing a property** is checked), this option is not
enabled.

**Maintain size and shape when editing a property (Move mode)**

Check this option to select the move mode (rather than the edit mode).
 In the move mode (checked), you can only modify the position of the
curve and cannot change the curve\'s shape.  In edit mode (unchecked),
you can modify both the shape and position of the curve.  This option is
available for all elements except groups.

When in the move mode, if you modify any node, all other nodes will be
updated equally so the shape of the curve will remain the same.

When in the edit mode, the following will apply:

- If you modify any node, only this node will change, and all other
  nodes will remain the same.
- If the curve is closed and you delete the start node, the end node
  will be updated with the value of the second node; if you delete the
  end node, the start node will be updated with the value of the next to
  last node.  The curve will remain closed.
- If the curve is closed and you delete any node other than the start
  and end node, only that node will be deleted.
- If the curve is open, only the node that the user selects to delete
  will be deleted.
- A curve must contain a minimum of two nodes. Therefore if there are
  only two nodes listed, neither node can be deleted.

### Geometry Tab Options for Circle Elements {#geometry-tab-options-for-circle-elements .heading3}

**Center X**

Sets an X value for the coordinate of the center point of the circle.

**Center Y**

Sets a Y value for the coordinate of the center point of the circle.

**Radius**

Sets the radius of circle elements.  When in move mode (**Maintain size
and shape when editing a property** is checked), this option is not
enabled.

**Maintain size and shape when editing a property (Move mode)**

Check this option to select the move mode (rather than the edit mode).
 In the move mode (checked), you can only modify the position of the
circle and cannot change the circle\'s shape.  In edit mode (unchecked),
you can modify both the shape and position of the circle.  This option
is available for all elements except groups.

### Geometry Tab Options for Ellipse Elements {#geometry-tab-options-for-ellipse-elements .heading3}

**Center X**

Sets an X value for the coordinate of the center point of the ellipse.

**Center Y**

Sets a Y value for the coordinate of the center point of the ellipse.

**Primary Axis**

Sets the length of the primary axis.  The ellipse orientation is based
on the primary axis.  When in move mode (**Maintain size and shape when
editing a property** is checked), this option is not enabled.

Secondary Axis

Sets the length of the secondary axis.  The secondary axis is
perpendicular to the primary axis.  When in move mode (**Maintain size
and shape when editing a property** is checked), this option is not
enabled.

**Rotation Angle**

Sets the angle of the primary axis of the ellipse.  Zero degrees is
horizontal to the X axis.  The angle increases in the counterclockwise
direction.  When in move mode (**Maintain size and shape when editing a
property** is checked), this option is not enabled.

**Maintain size and shape when editing a property (Move mode)**

Check this option to select the move mode (rather than edit mode).  In
the move mode (checked), you can only modify the position of the ellipse
and cannot change the its shape.  In edit mode (unchecked), you can
modify both the shape and position of the ellipse.  This option is
available for all elements except groups.

### Geometry Tab Options for Rectangle Elements {#geometry-tab-options-for-rectangle-elements .heading3}

**Lower left X**

Sets an X coordinate value for the lower-left corner of the rectangle.

**Lower left Y**

Sets a Y coordinate value for the lower-left corner of the rectangle.

**Lower right X**

Sets an X coordinate value for the lower-right corner of the rectangle.

**Lower right Y**

Sets a Y coordinate value for the lower-right corner of the rectangle.

**Upper right X**

Sets an X coordinate value for the upper-right corner of the rectangle.

**Upper right Y**

Sets a Y coordinate value for the upper-right corner of the rectangle.

**Upper left X**

Sets an X coordinate value for the upper-left corner of the rectangle.

**Upper left Y**

Sets a Y coordinate value for the upper-left corner of the rectangle.

**Height**

Sets the height of the rectangle or square.  When in move mode
(**Maintain size and shape when editing a property** is checked), this
option is not enabled.

**Width**

Sets the width of the rectangle or square.  When in move mode
(**Maintain size and shape when editing a property** is checked), this
option is not enabled.

**Angle**

Sets the orientation angle of the element.  Zero degrees is horizontal
to the X axis.  The angle increases in the counterclockwise direction.
 When in move mode (**Maintain size and shape when editing a property**
is checked), this option is not enabled.

**Maintain size and shape when editing a property (Move mode)**

Check this option to select the move mode (rather than the edit mode).
 In the move mode (checked), you can only modify the position of the
rectangle and cannot change the rectangle\'s shape.  In edit mode
(unchecked), you can modify both the shape and position of the
rectangle.  This option is available for all elements except groups.

When in move mode, if you modify any coordinates, the other three
coordinates will change accordingly, while height, width, and angle will
remain the same.

When in the edit mode, the following will apply:

- If you modify the height, then the centroid, width, and angle will
  remain the same, while the four coordinates will be updated based on
  the new height with the center point as anchor.
- If you modify the width, then the centroid, height, and angle will
  remain the same, while the four coordinates will be updated based on
  the new width with the center point as anchor.
- If you modify the angle, then the centroid, height, and width will
  remain the same, while the four coordinates will be updated based on
  the new angle with the center point as anchor.
- If you modify any coordinate, then the diagonally opposite corner and
  angle will remain the same, while the other coordinates, the width,
  and the height will be updated based on the new point with the
  diagonally opposite corner as anchor.

### Geometry Tab Options for Polygon Elements {#geometry-tab-options-for-polygon-elements .heading3}

**Vertices**

Lists the vertices on a selected polygon.  When you select a vertex from
the list, its X and Y values are displayed so you can edit them.

**Vertex X**

Sets the coordinates of the X vertex.

**Vertex Y**

Sets the coordinates of the Y vertex.

**Delete**

Select to delete a selected vertex.  When in move mode (**Maintain size
and shape when editing a property** is checked), this option is not
enabled.

**Maintain size and shape when editing a property (Move mode)**

Check this option to select the move mode (rather than the edit mode).
 In the move mode (checked), you can only modify the position of the
polygon and cannot change the polygon\'s shape.  In edit mode
(unchecked), you can modify both the shape and position of the polygon.
 This option is available for all elements except groups.

When in the move mode, if you modify any vertex, all other vertices will
be updated equally so the shape of the polygon will remain the same.

When in the edit mode, the following will apply:

- If you modify any vertex, only this vertex will change, and all other
  vertices will remain the same.
- If you delete the start vertex, the end vertex will be updated with
  the value of the second vertex; if you delete the end vertex, the
  start vertex will be updated with the value of the second-to-last
  vertex.  The polygon will remain closed.
- If you delete any vertex other than the start and end vertex, only
  that vertex will be deleted.
- A polygon must contain a minimum of four vertices. Therefore if there
  are only four vertices listed, none of the vertices can be deleted.

### Geometry Tab Options for Symbol Elements {#geometry-tab-options-for-symbol-elements .heading3}

**Origin X**

Sets the coordinates of the X origin of the symbol.

**Origin Y**

Sets the coordinates of the Y origin of the symbol.

**Scale Factor**

Sets the display scale of the symbol.  When in move mode (**Maintain
size and shape when editing a property** is checked), this option is not
enabled.

**Angle**

Sets the orientation angle of the symbol.  Zero degrees is horizontal to
the X axis.  The angle increases in the counterclockwise direction.
 When in move mode (**Maintain size and shape when editing a property**
is checked), this option is not enabled.

**Maintain size and shape when editing a property (Move mode)**

Check this option to select the move mode (rather than the edit mode).
 In the move mode (checked), you can only modify the position of the
symbol and cannot change the symbol\'s shape.  In edit mode (unchecked),
you can modify both the shape and position of the symbol.  This option
is available for all elements except groups.

When in move mode, you can move the symbol by changing the origin
values.

When in edit mode, you can change the size of the selected symbol by
changing the scale factor.  If you change the angle, the symbol will
rotate using the origin as the anchor point.
