##### Selecting Map Objects with the Select Tool {#t130871 .heading5}

Selecting features tells the software that you want to use them as input
to a command. Some commands only run on preselected features.  For
example, before you select the **Delete** command, you must select a
feature, image, or label to delete.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} In this product, features are
contained in feature classes, and the word *feature* refers to each
instance of a feature within a feature class.  Feature classes, images,
query results, and thematic displays in the map window are collectively
referred to as either features or map objects.\
 \
When you click the [![](arrowright.gif){#i130872 .expandicon
border="0"}Select
Tool](javascript:toggleBlock('130872') "select tool"){#h130872
.expandingblocktemplate target="_self"} button, the mouse cursor changes
to an arrow with a locate-zone indicator at the end. As you move the
mouse cursor, any feature that the [![](arrowright.gif){#i130874
.expandicon border="0"}locate
zone](javascript:toggleBlock('130874') "locate zone"){#h130874
.expandingblocktemplate target="_self"} passes over appears in the
highlight color. When a feature is highlighted, you can click to select
it. The size of the locate zone can be set using ![Application
button](o441016.png){#f441016 .hgdalloutputslinkedgeomediatemplate
height="24" width="45" vspace="0" hspace="0" align="bottom" border="0"}
**\> Options \> SmartLocate,** and the highlight and selection colors
can be set using ![Application button](o441016.png){#f441016_1
.hgdalloutputslinkedgeomediatemplate height="24" width="45" vspace="0"
hspace="0" align="bottom" border="0"} **\> Options \> Map Display**.\
 \
When you select an individual map feature, the following things happen:

::: {#d130874 .expandingblock style="display:none"}
The area within the circle at the tip of the cursor arrow or in the
center of the cross-hair that defines the range within which objects can
be located. The object highlights in the highlight color to indicate
where it is located. When an object is located, you can click to select
it. When selected, objects highlight in the select color.
:::

::: {#d130872 .expandingblock style="display:none"}
A command that allows you to locate map objects and to place them in a
select set.
:::

- The feature changes to the selection color.
- Applicable editing commands for the feature are enabled on the ribbon
  tabs.

When you select multiple features, they also change to the selection
color.\
 \
When you right click with the **Select Tool** in the map window, the
**Select Tool** right-click menu appears containing some frequently used
commands.  For more information, see the [Select Tool Right-Click
Menu](select_tool_right_mouse_menu.htm "Select Tool Right-Click Menu"){#h130877
.jumptemplate target="_self"} topic.\
 \
![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The menu displayed in GeoMedia
Desktop upon a right mouse click may not be the default menu delivered
by the software.  It is now possible for add-on applications to override
this menu with one of their own in GeoMedia Desktop.\
 \
When the PickQuick cursor glyph (ellipsis) is displayed on the **Select
Tool**, as you move the cursor over a button on the **PickQuick** dialog
box, a ToolTip is displayed showing the name and feature class or query
of the highlighted item.  For more information on PickQuick, see [Using
PickQuick to Select Map
Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173
.jumptemplate target="_self"}.\
 

### Select Sets {#select-sets .heading3}

A select set is one or more selected features.

Some commands, such as **Move Geometry**, will affect all selected
features simultaneously.  Select sets can contain a mixture of read-only
and read-write features.

To Select a Single Feature

1.  Activate the map window in which you want to select a feature.
2.  Click the **Select Tool** button.
3.  Click on a feature.

To Select Multiple Features

There are several ways to place multiple features in a select set.  When
the Select Tool is active, you can:

- Hold down the CTRL or SHIFT key while left clicking the highlighted
  features.

- Draw a fence with the Select Tool that encompasses the area containing
  the features you want in the select set.  The features included in the
  select set are determined by which **Selection** button (fence modes)
  is depressed.

  **Inside Fence** selects all features that fall completely within the
  fence.

  **Overlap Fence** selects all features that fall inside and are
  overlapped by the fence.

  The type of fence you can draw is determined by the following fence
  modes:

  **Default Selection** (the default) lets you draw a rectangular fence
  based on two input points.

  **Polygonal Selection** lets you place any number of points outlining
  a fence of any shape, so long as it has at least three points.

To Add or Remove Features to or from an Existing Select Set

1.  Activate the map window that contains the existing select set to
    which you want to add or from which you want to remove a feature.
2.  Click the **Select Tool** button.
3.  Press and hold the CTRL or SHIFT key, and then click on a selected
    feature.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- This command is only available when a map window is active.
- Features must be displayed, and the **Locatable** option of the legend
  entry must be set to **on** to be selected. See [Turning the Display
  of Graphics Associated with a Legend Entry On or Off in a Map
  Window](turning_the_display_of_graphics_.htm "Turning the Display of Graphics Associated with a Legend Entry On or Off in a Map Window"){#h131195
  .jumptemplate target="_self"} and [Making Graphics Associated with a
  Legend Entry Locatable in a Map
  Window](making_graphics_associated_with_.htm "Making Graphics Associated with a Legend Entry Locatable in a Map Window"){#h130994
  .jumptemplate target="_self"} for more information.
- The **PickQuick** dialog box appears if you position the cursor so
  that more than one feature is in the locate zone.
  **[PickQuick](javascript:toggleInline('131175') "PickQuick"){#h131175
  .expandinginlinetemplate target="_self"}**[ A tool that helps you to
  select map objects that overlap or objects that are hidden by other
  objects. When multiple objects are within the locate zone, the cursor
  changes to an ellipsis (three dots) and you click the mouse to display
  the **PickQuick** dialog box.]{#d131175 .expandinginline
  style="display:none"} allows you to select a single feature from among
  a list of multiple located features. See [Using PickQuick to Select
  Map
  Objects](using_pickquick_to_select_map_ob.htm "Using PickQuick to Select Map Objects"){#h131173_2
  .jumptemplate target="_self"} for more information.
- [SmartLocate](javascript:toggleInline('130908') "SmartLocate"){#h130908
  .expandinginlinetemplate target="_self"}[ A service that allows you to
  specify the size of the locate zone. Any map objects that fall within
  that locate zone can be selected.]{#d130908 .expandinginline
  style="display:none"} will locate a maximum of ten features
  simultaneously.
- You can select multiple features by pressing the SHIFT or CTRL key and
  then selecting a feature.
- You can click the **Select Tool** button, press and hold the left
  mouse button in the map window, and then drag the mouse to fence
  features. See [Using Fences to Select Map
  Objects](using_fences_to_select_map_objec.htm "Using Fences to Select Map Objects"){#h131229
  .jumptemplate target="_self"} for more information.
- You can use **Home \> Selection \> Select \> Select by Legend Entry**
  or **Vector \> Selection \> Select \> Select by Legend Entry** to add
  all instances of a [feature
  class](javascript:toggleInline('130930') "feature class"){#h130930
  .expandinginlinetemplate target="_self"}[ The classification to which
  each instance of a feature is assigned. For example, a data set
  generally consists of several feature classes, such as roads, bridges,
  schools, and churches.]{#d130930 .expandinginline
  style="display:none"} or a query to a select set. See [Selecting all
  Map Objects in a Legend
  Entry](selecting_all_map_objects_in_a_l.htm "Selecting All Map Objects in a Legend Entry"){#h131279
  .jumptemplate target="_self"} for more information.
- For the GeoMedia Desktop tiers only, handles appear around a selected
  feature from a read-write warehouse when you use the **Edit Geometry**
  command. You can define the color of handles using ![Application
  button](o441016.png){#f441016_2 .hgdalloutputslinkedgeomediatemplate
  height="24" width="45" vspace="0" hspace="0" align="bottom"
  border="0"} **\> Options \> Map Display** in the GeoMedia Desktop
  tiers.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Selecting Map Objects](130870.htm){target="_self"}                   |
|                                                                       |
| [Selecting All Map Objects in a Legend                                |
| Entry](selecting_all_map_objects_in_a_l.htm){target="_self"}          |
|                                                                       |
| [Using PickQuick to Select Map                                        |
| Objects](using_pickquick_to_select_map_ob.htm){target="_self"}        |
|                                                                       |
| [Using Fences to Select Map                                           |
| Objects](using_fences_to_select_map_objec.htm){target="_self"}        |
|                                                                       |
| [Unselecting All                                                      |
| Objects](unselecting_all_objects.htm){target="_self"}                 |
|                                                                       |
| [Clearing a Select Set](clearing_a_select_set.htm){target="_self"}    |
+-----------------------------------------------------------------------+
