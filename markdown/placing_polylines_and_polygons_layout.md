#### Placing Polylines and Polygons {#t132230 .heading4}

**(Layout Window Only)**

The **Polyline** or **Polygon** commands, accessed from the
**[Drawing](drawing_toolbox.htm "Drawing Toolbox"){#h131996
.jumptemplate target="_self"}** toolbox or tab in the layout window,
lets you place polyline or polygon elements in the layout window.  After
you click to define the start point of a polyline or polygon, the first
segment of the element is dynamically displayed with its end point
attached to the cursor or restricted by the key-in angle and/or length
as specified in the **Angle** and **Length** fields on the **Drawing**
toolbox.  The end point of the first segment is defined upon clicking,
and another segment starts to be drawn with its start point being the
end point of the previous segment.  Its end point is attached to the
cursor or restricted by the key-in angle and/or length.  The process is
continued until you double click or select **End** from the right-click
menu, or double click to end the placement.  To type in an angle and
length for the line, you must first make sure the **Lock** button beside
each text box is in the locked state.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Once placed, polylines and
polygons can be edited using the **[Select
Tool](editing_with_the_layout_select_tool.htm "Editing with the Layout Select Tool"){#h132069
.jumptemplate target="_self"}**
[editing](editing_with_the_layout_select_tool.htm "Editing with the Layout Select Tool"){#h132069_2
.jumptemplate target="_self"} and
**[Properties](displaying_and_modifying_layout_graphic_element_properties.htm "Displaying and Modifying Layout Graphic Element Properties"){#h132099
.jumptemplate target="_self"}** commands.

Placing a Polyline or Polygon Dynamically

1.  Open a layout window and make it active.

2.  Click the **Polyline** or **Polygon** command button.

3.  Click to place the first point.

    A line segment is shown dynamically with the end point attached to
    the cursor as the cursor moves.  The angle and length of the line
    segment are displayed dynamically in the **Angle** and **Length**
    fields as the cursor moves.

4.  Click to place the next point.

5.  Continue placing points until at least two points have been placed
    for the polyline or at least three points have been placed for the
    polygon.

6.  Click the right mouse button; then select **End** from the
    right-click menu to place the polyline or polygon.

###  {#section .heading3}

Placing a Polyline or Polygon Using Angle and Length Key-in

1.  Open a layout window and make it active.

2.  Click the **Polyline** or **Polygon** command button.

3.  Click the **Lock** button beside the **Angle** text box on the
    **Drawing** toolbox.

4.  Type the appropriate angle into the **Angle** text box.

5.  Move the cursor over the layout window to see the segment shown in
    dynamics constrained to the keyed in angle based on the cursor
    position.

6.  Click to place the first point of the segment.

    The first segment is temporarily placed and another line segment is
    started from the point just placed.

7.  Click the **Lock** button beside the **Length** text box on the
    **Drawing** toolbox.

8.  Type the appropriate length into the **Length** text box.

9.  Click to place the next point.

10. Continue placing points until at least two points have been placed
    for the polyline or at least three points have been placed for the
    polygon.

11. Double click to end the polyline or polygon.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Each element that is placed can be undone or redone with the
  **Undo**/**Redo** commands.
- Grid snap and element snaps are honored during placement.  In the
  locked state, the locked values take precedence over the snaps.
- Clicking the right mouse button during placement displays a
  right-click menu that will let you cancel if at least one point has
  been placed, end the element if at least two points have been placed
  for the polyline or at least three points have been placed for the
  polygon, or exit the command.
- Pressing BACKSPACE deletes the last placed vertex that is in a dynamic
  state.
- Pressing ESC exits the command if it is not in the middle of placing
  an element.  If ESC is pressed during placement, you will be asked to
  confirm whether or not the current element will be discarded.
- The units and precision for length on the **Drawing** toolbox for the
  **Polyline** and **Polygon** commands honors the unit and precision
  settings for **Distance** on the **Layout** tab of the **Options**
  dialog box.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Placing Additional Graphics in a Layout                              |
| Sheet](132223.htm){target="_self"}                                    |
|                                                                       |
| [Using the Drawing                                                    |
| Toolbox](using_the_drawing_toolbox.htm){target="_self"}               |
|                                                                       |
| [Placing Lines](placing_lines_layout.htm){target="_self"}             |
|                                                                       |
| [Placing a Curve](placing_a_curve.htm){target="_self"}                |
|                                                                       |
| [Placing an Arc by 3                                                  |
| Points](placing_an_arc_by_3_points.htm){target="_self"}               |
|                                                                       |
| [Placing a Circle by Center and                                       |
| Radius](placing_a_circle_by_center_and_radius.htm){target="_self"}    |
|                                                                       |
| [Placing Rectangles](placing_rectangles_layout.htm){target="_self"}   |
|                                                                       |
| [Placing an Ellipse](placing_an_ellipse.htm){target="_self"}          |
|                                                                       |
| [Placing Text in a Layout                                             |
| Window](placing_text_in_a_layout_window.htm){target="_self"}          |
|                                                                       |
| [Creating a Layout Window                                             |
| Symbol](create_a_symbol.htm){target="_self"}                          |
|                                                                       |
| [Setting an Active                                                    |
| Symbol](setting_an_active_symbol.htm){target="_self"}                 |
|                                                                       |
| [Placing an Active Symbol](placing_symbols.htm){target="_self"}       |
|                                                                       |
| [Changing Symbol                                                      |
| Properties](changing_symbol_properties.htm){target="_self"}           |
|                                                                       |
| [Inserting a Reference                                                |
| Grid](inserting_a_reference_grid.htm){target="_self"}                 |
|                                                                       |
| [Inserting a Reference                                                |
| Index](inserting_a_reference_index.htm){target="_self"}               |
+-----------------------------------------------------------------------+
