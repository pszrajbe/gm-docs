##### Using PickQuick to Select Map Objects {#t131174 .heading5}

[PickQuick](javascript:toggleInline('131175') "PickQuick"){#h131175
.expandinginlinetemplate target="_self"}[ A tool that helps you to
select map objects that overlap or objects that are hidden by other
objects. When multiple objects are within the locate zone, the cursor
changes to an ellipsis (three dots) and you click the mouse to display
the **PickQuick** dialog box.]{#d131175 .expandinginline
style="display:none"} allows you to select a single feature from a list
of multiple features. As you move the mouse cursor over features without
clicking a mouse button, selectable features are displayed in the
highlight color. If you move the mouse cursor away from a highlighted
feature, it returns to its original color. If you click while a feature
is highlighted, that feature will be selected in the select color.

If you want to select a feature that overlaps other features, and you
cannot highlight the feature you want by moving the cursor over it, you
can use the **PickQuick** dialog box. Move the mouse cursor over the
features and pause the mouse. When the software shows an ellipsis at the
mouse cursor, click the left mouse button to show the **PickQuick**
dialog box.  You can also set the **Always display PickQuick dialog on
locate** option on the
**[SmartLocate](smartlocate_tab.htm "SmartLocate Tab"){#h130912
.jumptemplate target="_self"}** tab of the **Options** dialog box so
that any time there is more than one locatable object inside the locate
tolerance of the cursor and you do a left mouse click, the **PickQuick**
dialog box will display without having to wait for the ellipsis cursor
to appear.

As you move the mouse cursor over each button on this dialog box, one of
the overlapping features highlights. To select the highlighted feature,
click the related number on the dialog box.

When the PickQuick cursor glyph (ellipsis) is displayed on the Select
Tool, as you move the cursor over a button on this dialog box, a ToolTip
is displayed showing the name of the feature class or query of the
highlighted item.  If the **Add connection prefix to feature names**
option is checked on the
**[General](general_tab00000157.htm "General Tab (Options Dialog Box)"){#h130888
.jumptemplate target="_self"}**
[tab](general_tab00000157.htm "General Tab (Options Dialog Box)"){#h130888_2
.jumptemplate target="_self"} of the **Options** dialog box, the feature
class name will be prefixed with the connection name.  If a map window
ToolTip has been defined for the legend entry associated with the
highlighted item, the text for the map window ToolTip will be displayed.
 For more information on setting map window ToolTips, see the **Map
Window ToolTip** menu item in the [Legend Right-Click
Menu](legend_right_mouse_menu.htm "Legend Right-Click Menu"){#h130976
.jumptemplate target="_self"} topic.

To Use PickQuick to Select a Map Object

1.  Activate the [map
    window](javascript:toggleInline('130837') "map window"){#h130837
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837 .expandinginline
    style="display:none"} in which you want to select a feature.

2.  Move the mouse so it is positioned above overlapping objects, then
    pause the mouse.

    An ellipse cursor appears.

3.  Click the left mouse button.

    The **PickQuick** dialog box appears.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}If the **Always
    display PickQuick dialog on locate** option is selected on the
    **SmartLocate** tab of the **Options** dialog box, the **PickQuick**
    dialog box will appear automatically if there is more than one
    object within the locate tolerance of the cursor and you do a left
    mouse click.  No pausing the mouse, waiting for the ellipses cursor
    to appear, is required to display the **PickQuick** dialog box on
    this mode

4.  Click the number that corresponds to the highlighted feature you
    want to select.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- This command is available only when a map window is active.
- The [![](arrowright.gif){#i130872 .expandicon border="0"}Select
  Tool](javascript:toggleBlock('130872') "select tool"){#h130872
  .expandingblocktemplate target="_self"} must be active to use this
  command. See [Selecting Map Objects with the Select
  Tool](selecting_map_objects_with_the_s.htm "Selecting Map Objects with the Select Tool"){#h130879
  .jumptemplate target="_self"} for more information.

  ::: {#d130872 .expandingblock style="display:none"}
  A command that allows you to locate map objects and to place them in a
  select set.
  :::
- You can change the select and highlight colors using ![Application
  button](o441016.png){#f441016 .hgdalloutputslinkedgeomediatemplate
  height="24" width="45" vspace="0" hspace="0" align="bottom"
  border="0"} **\> Options \> [Map
  Display](map_display_tab.htm "Map Display Tab"){#h130898 .jumptemplate
  target="_self"}**.
- PickQuick supports keyboard navigation.  You can use the arrow keys to
  navigate among the items, and the space bar to select\\unselect items.
   You use the CTRL and SHIFT keys in the conventional way to select and
  unselect groups of items in multi-select mode.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Selecting Map Objects](130870.htm){target="_self"}                   |
|                                                                       |
| [Selecting Map Objects with the Select                                |
| Tool](selecting_map_objects_with_the_s.htm){target="_self"}           |
|                                                                       |
| [Selecting All Map Objects in a Legend                                |
| Entry](selecting_all_map_objects_in_a_l.htm){target="_self"}          |
|                                                                       |
| [Using Fences to Select Map                                           |
| Objects](using_fences_to_select_map_objec.htm){target="_self"}        |
|                                                                       |
| [Unselecting All                                                      |
| Objects](unselecting_all_objects.htm){target="_self"}                 |
|                                                                       |
| [Clearing a Select Set](clearing_a_select_set.htm){target="_self"}    |
+-----------------------------------------------------------------------+
