## Drawing Toolbox {#t131997 .heading2}

**(Layout Window Only)**

The **Drawing** toolbox in the layout window provides tools for placing
and editing graphic elements and for altering the active linear and fill
styles.  The toolbox may also be used to apply those styles to the
elements in the select set.  Commands on the toolbox are accessible only
when a layout window is active.

### Toolbox Options {#toolbox-options .heading3}

**Draw**

Select this button to display a menu of commands that operate on the
graphic elements in a select set and to access commands to create a
symbol and to set the active symbol for placement.  For more information
on these commands, see the [Draw
Menu](draw_menu.htm "Draw Menu"){#h131998 .jumptemplate target="_self"}.

**Select Tool**

Click to select elements in the active layout sheet and to terminate any
other active commands.  When you select this command, the cursor appears
as a northwest arrow, and you can select an object or set of objects in
the layout window.  This is the default active command in the layout
window, and is the active command when no other commands are active.
 For more information, see [Using the Layout Select
Tool](select_tool00000548.htm "Using the Layout Select Tool"){#h132101
.jumptemplate target="_self"}.

**Placement Tools**

Click to access several placement commands.  The toolbox always displays
the button for the active placement command.  You can either click on
the active button to start the corresponding placement command or click
on the drop- down button (next to the command button) to select another
placement command from a palette of buttons.

**Editing Tools**

Click to access several of the edit commands.  The toolbox always
displays the button for the active editing command.  You can either
click on the active button to start the corresponding editing command or
click on the drop-down button (next to the command button) to select
another command from a palette of buttons.

**Text**

Select to place one or more text boxes into which you can place text.

**Delete**

Click to delete the objects in a select set.

**Apply Linear Style**

Click to apply the active linear style to the objects in the select set.
 This button also provides a preview for the active linear style that is
updated when a change is made to the line color, line width, line
pattern, line terminators, or caps and joins settings.  The drop-down
button beside the **Apply Linear Style** button brings up a menu
containing two options:  **Use Simple Line Style** and **Select Map
Window Line Style**. **Use Simple Line Style** enables all the controls
on the **Drawing** toolbox and sets the active style to a **Simple**
line style defined by those controls, that is, you can edit simple line
styles at the component (color, width, and so on) level using the
toolbox.  **Select Map Window Line Style** opens the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** dialog box, which in this context, is
restricted to linear styles.  When choosing a named style, the remainder
of the toolbox buttons are disabled, so you cannot edit the style as in
the first option.  Also in this case, the style definition is converted
to a layout window style definition.  Some aspects of a complex style
definition may be lost during this process, and special handling is
required for point style types used in pattern line styles.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can also define simple line
styles or select a map window style from the named styles of the
GeoWorkspace through the corresponding **Properties** dialog box
options.

**Line Color**

Click the paintbrush button to apply the active line color to the
objects in the select set.  The active color appears in the area below
the paintbrush.  To specify a different color as the active color and to
apply it to objects in the select set, select the drop-down button (next
to the command button) to open the **Select** **Color** dialog box; then
select the new color with a single mouse click on the color.  This
button is only enabled when the **Simple** style is active.  The **No
Line** option is available on the dialog box when you are selecting a
line color.

**Line Width**

Click this button to apply the active line width to objects in the
select set.  To change the active line width, click the drop- down
button (next to the command button) to select from a list of available
line widths.  The units are based on the current setting defined for the
**Style** unit on the **Layout** tab of the **Options** dialog box (for
example, mm, cm, in), and are displayed with three decimal places of
precision.  This button is only enabled when a **Simple** style is
active.

**Line Pattern**

Click this button to apply the active line pattern to objects in the
select set.  To change the active line pattern, click the drop-down
button (next to the command button) to select from a list of predefined
line patterns.  This button is only enabled with a **Simple** style is
active.

**Line Terminators**

Click this button to apply the active begin and end line terminator
styles to objects in the select set.  The terminator styles cannot be
applied to rectangles, circles, ellipses, or polygons.  To change the
active set of line terminators, click the drop-down button (next to the
command button) to open the **[Line
Terminators](line_terminators_dialog_box.htm "Line Terminators Dialog Box"){#h132113
.jumptemplate target="_self"}** dialog box; then select from predefined
lists for the **Begin** and **End** terminators**.** This button is only
enabled when a **Simple** style is active.

**Caps and Joins**

Click this button to apply the active linear start and end cap and
mid-line join style to objects in the select set.  The active cap and
join settings are only applied where appropriate. For example, mid-line
join settings are ignored for lines and arcs, and start and end cap
settings are ignored for circles and ellipses.   The active set of
linear cap and join settings can be modified by clicking the drop-down
button, which displays the **[Caps and
Joins](caps_and_joins_dialog_box.htm "Caps and Joins Dialog Box"){#h132115
.jumptemplate target="_self"}** dialog box for defining the type of
begin and end caps, and the mid-line joins.  This button is only enabled
when a **Simple** style is active.

**Fill**

Click to apply a solid color fill to rectangles, circles, ellipses, and
polygons.  To define the color, click the drop-down button (next to the
command button) to open the **Select Color** dialog box, on which a
thick border around a color indicates an active color.  You can select
the color from this palette.  If you require more colors, select **More
Colors** on the **Select Color** dialog box to open the **Color** dialog
box to define and select a custom color.  The active color appears at
the bottom of the **Fill** button under the paint-can icon.  If set to
**No Fill**, no fill color is selected, and a color will not appear on
the **Fill** button.

**Additional Options**

The following options appear on the **Drawing** toolbox when particular
placement or editing commands are selected.

**Angle**

Displays the angle of spin for the **Spin** command when you are
rotating elements dynamically and shows the directional angle of
placement for the **Line**, **Polyline**, and **Polygon** commands.
 When the associated **Lock** button is depressed, this text box allows
you to type in an angle. This box accepts positive or negative values. A
positive value is counterclockwise from the x axis, and a negative value
is clockwise from the x axis.

**Length**

Displays the length for placement for the **Line**, **Polyline**, and
**Polygon** commands.  When the associated **Lock** button is depressed,
it allows you to type in a line length. This box accepts only positive
values.  The units are based on the current setting defined for the
**Distance** unit on the **Layout** tab on the **Options** dialog box
(for example, mm, cm, in).

**Width**

Displays the width for placement for the **Rectangle** command.  When
the associated **Lock** button is depressed, it allows you to type in
the rectangle width.  The units are based on the current setting defined
for the **Distance** unit on the **Layout** tab on the **Options**
dialog box (for example, mm, cm, in).

**Height**

Displays the height for placement for the **Rectangle** command.  When
the associated **Lock** button is depressed, it allows you to type in
the rectangle height.  The units are based on the current setting
defined for the **Distance** unit on the **Layout** tab on the
**Options** dialog box (for example, mm, cm, in).

**Radius**

Displays the radius for placement for the **Circle** command.  When the
associated **Lock** button is depressed, it allows you to type in the
radius of the circle.  The units are based on the current setting
defined for the **Distance** unit on the **Layout** tab on the
**Options** dialog box (for example, mm, cm, in).

**Scale factor**

Displays the scale factor for the **Scale** command of the selected
element (always displayed as 1).  When the associated **Lock** button is
depressed, it allows you to type in a new scale factor for the edit.
 After the edit has been performed, the scale factor reverts back to 1.

**Lock**

Click to determine whether or not the **Angle**, **Length**, **Width**,
**Height**, **Radius**, or **Scale factor** text boxes are in a locked
state.  When locked, you may type in a value in the text box.
