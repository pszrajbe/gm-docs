## PickQuick Dialog Box {#t131612 .heading2}

Allows you to specify the [map
object](javascript:toggleInline('130900') "map object"){#h130900
.expandinginlinetemplate target="_self"}[ Features, labels, and images
that appear in a map window.]{#d130900 .expandinginline
style="display:none"} you want to select when multiple features are
close to each other or overlapping.  The **Always display PickQuick
dialog on locate** check box on the
**[SmartLocate](smartlocate_tab.htm "SmartLocate Tab"){#h130912
.jumptemplate target="_self"}** tab of the **Options** dialog box lets
you control the Select Tool behavior. When this check box is checked,
the **PickQuick** dialog box is displayed whenever you do a left mouse
click and there is more than one object inside the locate tolerance.  If
there is only one object inside the locate tolerance, the object is
selected without the **PickQuick** dialog box displaying.  

When this check box is not checked, there are multiple features within
the locate zone, and you pause the cursor over them, an ellipsis (three
dots) appears at the lower-right edge of the Select Tool.  If you left
click when the ellipsis is displayed, the **PickQuick** dialog box
appears.  A numbered button is displayed for each selectable feature. If
there are more than six features, the dialog box appears with scroll
buttons that allow you to navigate and choose which of the selectable
features will be viewed. To select feature number 10, for example, you
use the scroll button to display feature 10 in one of the six buttons on
the dialog box; then select the feature number.

When selecting items, you can click to select or to unselect a single
item.  Ctrl+Click allows you to add to the selection or to unselect an
item already selected.  Shift+Click allows you to select a range of
items.

When the PickQuick cursor glyph (ellipsis) is displayed on the Select
Tool, as you hover the cursor over a button on this dialog box, a
ToolTip is displayed showing the name of the feature class or query of
the highlighted item.  If the **Add connection prefix to feature names**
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

### Dialog Box Options {#dialog-box-options .heading3}

**Select Object**

Specifies which map object you want to select. Move the mouse cursor
over a button to highlight the number and its corresponding map object,
and to display a tool tip with the feature class name or query name.
Click the left mouse button to select the map object and to dismiss the
dialog box.

**\<**

Scrolls the **Select Object** buttons backward. Press and hold the
button to rapidly scroll the buttons. This button is disabled if the
leftmost button is **1** and is only available if more than six map
objects are in the set.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When the **PickQuick** dialog box
is horizontal, you can also use the left arrow key on your keyboard to
scroll through the list in descending order.  When the dialog box is
vertical, the up and down arrow keys perform the same action.  The space
bar performs the same function as the left mouse click.  When using the
keyboard, a ToolTip displaying the feature name will be shown
immediately when the current item is highlighted.  If a map window
ToolTip has been defined for the legend entry associated with the
highlighted item, the text for the map window ToolTip will be displayed.

**\>**

Scrolls the **Select Object** buttons forward. Press and hold the button
to rapidly scroll the buttons. This button is disabled if the rightmost
button is the number of the last map object
[PickQuick](javascript:toggleInline('131175') "PickQuick"){#h131175
.expandinginlinetemplate target="_self"}[ A tool that helps you to
select map objects that overlap or objects that are hidden by other
objects. When multiple objects are within the locate zone, the cursor
changes to an ellipsis (three dots) and you click the mouse to display
the **PickQuick** dialog box.]{#d131175 .expandinginline
style="display:none"} found and is only available if more than six map
objects are in the set.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When the **PickQuick** dialog box
is horizontal, you can also use the right arrow key on your keyboard to
scroll through the list in ascending order.  When the dialog box is
vertical, the up and down arrow keys perform the same function.  The
space bar performs the same function as the left mouse click.  When
using the keyboard, a ToolTip displaying the feature name will be shown
immediately when the current item is highlighted.  If a map window
ToolTip has been defined for the legend entry associated with the
highlighted item, the text for the map window ToolTip will be displayed.
