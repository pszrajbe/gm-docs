## Editing Rectangles with the Layout Select Tool {#t132092 .heading2}

**(Layout Window Only)**

The **Layout Select Tool** editing commands allow you to modify
rectangles in the layout window using drag and drop.  The editing
commands are automatically started by the **Layout Select Tool** when a
single element is selected.  When multiple elements are selected, the
common edit command is started.  A right-click menu can also be assessed
for additional actions, the contents of which depends on the element
type and action being performed.  For more information on these menus,
see [Layout Select Tool Right-Click
Menus](layout_select_tool_right_mouse_menu.htm "Layout Select Tool Right-Click Menus"){#h132071
.jumptemplate target="_self"}.

1.  Select a rectangle in the layout window.

    Eight handles appear representing the four corners and four
    mid-points of the minimum bounding rectangle.

2.  With the cursor on a handle, press and hold the left mouse button to
    drag the handle and to modify the rectangle dynamically.  The
    opposite handle of the handle being dragged serves as a reference
    point that will remain fixed while determining the new minimum
    bounding rectangle.

    OR

    To maintain the aspect ratio of the rectangle, hold down the SHIFT
    key while dragging the handle.

    OR

    To change the width and/or height by key-in, depress the **Lock**
    button for each corresponding field on the
    **[Drawing](drawing_toolbox.htm "Drawing Toolbox"){#h131996
    .jumptemplate target="_self"}** toolbox to change it to lock mode,
    and enter the value in the text box, which dynamically modifies the
    rectangle.  (If either **Height** or **Width** is locked, holding
    down the SHIFT key while dragging will not maintain the aspect
    ratio.)  The centroid of the rectangle\'s minimum bounding rectangle
    is used as a reference point to resize the rectangle when either the
    height or the width is locked.

Each rectangle may have a different anchor point, orientation, and
angle, depending on the way it was drawn, spun, or flipped.  To simplify
the attributes of the rectangle, regardless of the properties that are
stored with it, the **Edit Rectangle** command always transforms the
rectangle into the following standardized format when it writes the
rectangle:

- The angle of the rectangle will always be greater than -45 degrees and
  less than or equal to 45.
- The lowest-left corner of the rectangle will always be the anchor
  point.
- The angle and the width of the rectangle are determined by the
  lowest-left corner and the lowest-right corner.
- The orientation of a rectangle will always be counterclockwise.
- A rotation angle of 90, 180, and 270 degrees will always be treated as
  0 degrees.
- The width and height of the rectangle will swap when it is rotated by
  90 degrees and 270 degrees.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- You can right click on the rectangle to bring up the **Editing**
  right-click menu, which allows you to cut, copy, paste, change display
  order, and view or edit the properties of the element.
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
