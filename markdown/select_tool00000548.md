#### Using the Layout Select Tool {#t132102 .heading4}

**(Layout Window)**

The **Layout Select Tool** on the **Drawing** toolbox allows you to
select an object or set of objects in a layout window with the mouse
cursor.  When selected, the pointer is changed to the arrow-shaped
selection cursor so that you can select, modify, and manipulate
elements. The circle at the end of the pointer arrow is the [locate
zone](javascript:toggleInline('132103') "locate zone"){#h132103
.expandinginlinetemplate target="_self"}[ A circular area at the center
of the crosshair cursor or at the end of the arrow cursor. The locate
zone specifies how close the cursor must be to an element you want to
recognize or select. You can define the size of the locate zone with the
**SmartSnap Settings** command.]{#d132103 .expandinginline
style="display:none"} .

**Layout Select Tool** supports moving elements horizontally or
vertically (also known as **Nudge**) using the arrow keys.  Elements can
be moved once they have been selected and the arrow keys (up, down,
left, and right) are pressed down to move them in steps equal to the
setting in the **Grid** and **Nudge Subinterval spacing** option on the
Layout tab of the **Options** dialog box.  If **[Grid
Snap](grid_snap_command.htm "Using the Grid Snap Command"){#h132027
.jumptemplate target="_self"}** is on, the nudged element will always
snap to the nearest existing grid line in the direction it is being
nudged.  For example, if a polyline is being nudged up, the vertex with
the highest Y component will snap to the nearest horizontal grid line
above its original position.  If it is being nudged to the right, the
vertex with the greatest X component will snap to the nearest vertical
grid line to the right of its original position.  If the CTRL key is
held down while pressing any of the arrow keys, the elements are moved
in steps equal to one tenth of the **Grid** and **Nudge Subinterval
spacing** setting.  If **Grid Snap** is on, then an element nudged with
the CTRL key held down will snap to an existing grid only if it is
within one tenth of the subinterval spacing of an existing grid. If the
arrow key is held down, then the elements will move continuously as long
as the key is held down.

In addition to edits with the arrow keys, this command, in conjunction
with the **Layout Select Tool** editing commands, allows you to move
elements using drag and drop.  For more information on the editing
commands, see [Editing with the Layout Select
Tool](editing_with_the_layout_select_tool.htm "Editing with the Layout Select Tool"){#h132069
.jumptemplate target="_self"}.  A right-click menu can also be accessed
for additional actions, the contents of which depends on the element
type and action being performed.  For more information, see [Layout
Select Tool Right-Click
Menu](layout_select_tool_right_mouse_menu.htm "Layout Select Tool Right-Click Menus"){#h132071
.jumptemplate target="_self"}.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If an area element is not filled,
it can only be located and selected by its boundary.  If an area element
in the layout is filled in versions prior to 5.2, the filled element is
actually a \"flood\" element in that it would flood a topologically
enclosed space between multiple elements, also known as a face.
 **Fill** in the layout prior to 5.2 could also be used to simply flood
the interior of a single element.  When a flood element is selected in
5.2, it highlights while the area element does not highlight (the area
element and the flood element are treated as separate elements).  If an
area element is filled with the **Fill** command in 5.2, the element can
be located and selected by either its boundary or anywhere inside its
boundary.  If an area element is selected either by clicking on or
inside its boundary, only the boundary is highlighted and not the fill.

To Select a Single Element When a Single Element is Under the Cursor

1.  Click on the element to highlight it.

2.  Left click to clear the existing select set and to select the
    element.

    OR

    Left click on the highlighted element while holding SHIFT or CTRL to
    remove it from the select set.

    OR

    Right click on the highlighted element to open the right-click menu
    of modification commands for the selected element type.

    OR

    Left double click to open the
    [Properties](element_properties_dialog_box.htm "Properties Dialog Box (Layout Window)"){#h132073
    .jumptemplate target="_self"} dialog box for the selected object.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Holding SHIFT or
    CTRL while left clicking on an element that is not highlighted will
    add it to the select set.

To Select a Single Element When Multiple Objects are Under the Cursor

1.  Click on the group of elements under the cursor.

    The first located item, based on the Top Down/Bottom Up setting) is
    highlighted.

2.  Left click to add the first located item to the select set and to
    start the modification command for the selected element type.

    OR

    Right click to open the right-click menu of modification commands
    for the selected element type.

    OR

    Left double click to open the
    **[Properties](element_properties_dialog_box.htm "Properties Dialog Box (Layout Window)"){#h132073_2
    .jumptemplate target="_self"}** dialog box for the selected object.

    OR

    Continue to Step 4.

3.  Left click again without moving the cursor to remove the first item
    from the select and add the next item in the located items
    collection to the select set.  (Left clicking yet again will cause
    the present item to be removed from the select set and the next item
    to be added.  If the last located item is in the select set and you
    left click again, that item is removed from the select set and the
    first item is added again, starting the cycle over.)

    The element is selected and the modification command for the
    selected element type is started.

4.  In the case of an element group, pause to allow an ellipsis to
    display beside the cursor; then left click to display the
    **[PickQuick](pickquick_dialog_box.htm "PickQuick Dialog Box"){#h131611
    .jumptemplate target="_self"}** dialog box.

5.  Move the cursor over each box on the **PickQuick** dialog box to
    highlight the corresponding items and to display the element type in
    the status bar; then left click on the appropriate box to select the
    element and dismiss the **PickQuick** dialog box.

    The element is selected and the modification command for the
    selected element type is started.

To Select Multiple Objects

1.  Place a fence around the elements you wish to select.

    OR

    Press the SHIFT or CTRL key while clicking on the elements.

If the SHIFT or CTRL key are pressed when an element that isn\'t already
in the select set is selected, it will be added to the select set.  On
the other hand, if the element is already in the select set, it will be
removed from the select set.  However, if a fence is drawn with SHIFT or
CTRL pressed, items that are already in the select set will not be
unselected.

All of this holds true during cyclic selection (clicking at the same
location without moving the cursor).  If multiple elements are on top of
one another, clicking on them with the SHIFT or CTRL key pressed results
in the first element being added to the select set.  Clicking again
without moving the cursor and with the SHIFT or CTRL pressed results in
the next item being added.  You can continue in this fashion until all
of the elements are added to the same select set.  Another click with
SHIFT or CTRL pressed results in the first item being removed from the
select set, because it was already selected.  If the cursor is moved and
you left click with SHIFT or CTRL pressed, then first time is removed or
added to the select set based upon whether it was already in the select
set or not.  Use **PickQuick** if you want to select non-contiguous
elements in the stack (the first and third element, for example).

Selecting multiple elements starts the command modify command, which
includes the following actions:  cut, copy and paste, delete, and move
(via drag and drop).

For more information, see the [Select Tool Ribbon
Bar](select_tool_ribbon_bar.htm "Selection Group"){#h132106
.jumptemplate target="_self"}.

+--------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                             |
|                                                                                      |
| [Editing Graphics in a Layout Window](132245.htm){target="_self"}                    |
|                                                                                      |
| [Editing Text in a Layout                                                            |
| Window](editing_text_in_a_layout_window.htm){target="_self"}                         |
|                                                                                      |
| [Changing Text Properties in the Layout                                              |
| Window](changing_text_properties_in_the_layout_window.htm){target="_self"}           |
|                                                                                      |
| [Changing North Arrow Properties in the Layout                                       |
| Window](changing_north_arrow_properties_in_the_layout_window.htm){target="_self"}    |
|                                                                                      |
| [Changing Scale Bar Properties in the Layout                                         |
| Window](changing_scale_bar_properties_in_the_layout_window.htm){target="_self"}      |
|                                                                                      |
| [Undoing an Action](undoing_an_action_in_the_layout_.htm){target="_self"}            |
|                                                                                      |
| [Redoing an Action](redoing_an_action_in_the_layout_.htm){target="_self"}            |
|                                                                                      |
| [Cut Command](cut_command.htm){target="_self"}                                       |
|                                                                                      |
| [Copy Command](copy_command.htm){target="_self"}                                     |
|                                                                                      |
| [Paste Command](paste_command.htm){target="_self"}                                   |
|                                                                                      |
| [Paste Special Command](paste_special_command.htm){target="_self"}                   |
|                                                                                      |
| [Select All Command](select_all_command.htm){target="_self"}                         |
|                                                                                      |
| [Delete Command](delete_command.htm){target="_self"}                                 |
|                                                                                      |
| [Links Command](links_command.htm){target="_self"}                                   |
|                                                                                      |
| [Editing with the Layout Select                                                      |
| Tool](editing_with_the_layout_select_tool.htm){target="_self"}                       |
|                                                                                      |
| [Selection Group](select_tool_ribbon_bar.htm){target="_self"}                        |
|                                                                                      |
| [Moving/Copying Elements in the Layout                                               |
| Window](moving_copying_elements_in_the_layout_window.htm){target="_self"}            |
|                                                                                      |
| [Scaling Elements in the Layout                                                      |
| Window](scaling_elements_in_the_layout_window.htm){target="_self"}                   |
|                                                                                      |
| [Extending Elements to Intersection in the Layout                                    |
| Window](extending_elements_to_intersection_in_the_layout_window.htm){target="_self"} |
|                                                                                      |
| [Trimming Elements to Intersection in the Layout                                     |
| Window](trimming_elements_to_intersection_in_the_layout_window.htm){target="_self"}  |
|                                                                                      |
| [Bring to Front Command](bring_to_front_command.htm){target="_self"}                 |
|                                                                                      |
| [Send To Back Command](send_to_back_command.htm){target="_self"}                     |
|                                                                                      |
| [Bringing an Element Forward in the Display                                          |
| Order](pull_an_element_up_in_the_displa.htm){target="_self"}                         |
|                                                                                      |
| [Sending an Element Backward in the Display                                          |
| Order](push_an_element_down_in_the_disp.htm){target="_self"}                         |
|                                                                                      |
| [Using Layers in the Layout Window](layers_command.htm){target="_self"}              |
|                                                                                      |
| [Using the Layer Groups Command](layer_groups_command.htm){target="_self"}           |
|                                                                                      |
| [Grouping Elements](group_command.htm){target="_self"}                               |
|                                                                                      |
| [UnGrouping Elements](ungroup.htm){target="_self"}                                   |
|                                                                                      |
| [Aligning Left](aligning_left.htm){target="_self"}                                   |
|                                                                                      |
| [Aligning Right](aligning_right.htm){target="_self"}                                 |
|                                                                                      |
| [Aligning Bottom](aligning_bottom.htm){target="_self"}                               |
|                                                                                      |
| [Aligning Top](aligning_top.htm){target="_self"}                                     |
|                                                                                      |
| [Aligning Middle](aligning_middle.htm){target="_self"}                               |
|                                                                                      |
| [Aligning Center](aligning_center.htm){target="_self"}                               |
|                                                                                      |
| [Nudging Elements Up](nudging_elements_up.htm){target="_self"}                       |
|                                                                                      |
| [Nudging Elements Down](nudging_elements_down.htm){target="_self"}                   |
|                                                                                      |
| [Nudging Elements Left](nudging_elements_left.htm){target="_self"}                   |
|                                                                                      |
| [Nudging Elements Right](nudging_elements_right.htm){target="_self"}                 |
|                                                                                      |
| [Distributing Objects                                                                |
| Horizontally](distributing_objects_horizontally.htm){target="_self"}                 |
|                                                                                      |
| [Distributing Objects                                                                |
| Vertically](distributing_objects_vertically.htm){target="_self"}                     |
|                                                                                      |
| [Spinning Graphic Elements in the Layout                                             |
| Window](spinning_graphic_elements_in_the_layout_window.htm){target="_self"}          |
|                                                                                      |
| [Spinning Layout Window Graphic Elements to the                                      |
| Left](spinning_layout_window_graphic_elements_to_the_left.htm){target="_self"}       |
|                                                                                      |
| [Spinning Layout Window Graphic Elements to the                                      |
| Right](spinning_layout_window_graphic_elements_to_the_right.htm){target="_self"}     |
|                                                                                      |
| [Flipping Layout Window Elements                                                     |
| Horizontally](flipping_layout_window_elements_horizontally.htm){target="_self"}      |
|                                                                                      |
| [Flipping Layout Window Elements                                                     |
| Vertically](flipping_layout_window_elements_vertically.htm){target="_self"}          |
+--------------------------------------------------------------------------------------+
