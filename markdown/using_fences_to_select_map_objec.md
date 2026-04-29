##### Using Fences to Select Map Objects {#t131230 .heading5}

In addition to selecting each individual feature to place it in a
[select set](javascript:toggleInline('131187') "select set"){#h131187
.expandinginlinetemplate target="_self"}[ A group of map objects
selected for simultaneous manipulation. When in a select set, map
objects appear in another color.]{#d131187 .expandinginline
style="display:none"} , you can use a fence to select whole areas of
features in the [map
window](javascript:toggleInline('130837') "map window"){#h130837
.expandinginlinetemplate target="_self"}[ The window in which you view
feature geometries, images and labels, as well as the North arrow, scale
bar, and legend.]{#d130837 .expandinginline style="display:none"} . To
select the features using a fence, you must select the type of fence
mode you want, and then place the fence.

You can then use the **Edit** commands to manipulate features in the
fence.

When you use fences to select multiple features, you can use the
following commands to manipulate these features:

- **Delete**
- **Move**
- **Delete Geometry**
- **Edit Geometry**
- **Spin** (This command will only manipulate
  [labels](javascript:toggleInline('130865') "labels"){#h130865
  .expandinginlinetemplate target="_self"}[ Text strings for display in
  a map window that you insert as features in a feature class of a
  warehouse, or output as a query in a GeoWorkspace.]{#d130865
  .expandinginline style="display:none"} and
  [point](javascript:toggleInline('131091') "point geometry"){#h131091
  .expandinginlinetemplate target="_self"}[ A single dot on a map that
  represents the location of a feature.]{#d131091 .expandinginline
  style="display:none"}
  [features](javascript:toggleInline('130859') "feature"){#h130859
  .expandinginlinetemplate target="_self"}[ A geographic entity that is
  represented on a map by geometry and defined by nongraphic attributes
  in the database. A single instance of a feature within a feature
  class.]{#d130859 .expandinginline style="display:none"} )

There are two fence modes you can use:

- **Inside Fence** \-\-- If you use inside fence mode, only features
  completely enclosed within the fence will be selected.  

  The following example shows the results if you fence feature geometry
  using inside fence mode and then use the **Delete Geometry** command
  from the **Edit** menu.

![](o131231.png){#f131231 .hgdalloutputslinkedgeomediatemplate
height="259" width="610" vspace="0" hspace="0" align="bottom"
border="0"}

- **Overlap Fence** **\-\--** If you use the overlap fence mode, any
  feature enclosed within the fence or that is partially enclosed within
  the fence will be selected.  

  The following example shows the results if you fence feature geometry
  using overlap mode and then use the **Delete Geometry** command from
  the **Edit** menu.

![](o131232.png){#f131232 .hgdalloutputslinkedgeomediatemplate
height="258" width="605" vspace="0" hspace="0" align="bottom"
border="0"}

To Place a Fence in a Map Window

1.  Activate the map window in which you want to place the fence.
2.  Do one of the following:
    - Click the **Inside Mode** ribbon bar button
      ![](o131233.png){#f131233 .hgdalloutputslinkedgeomediatemplate
      height="32" width="34" vspace="0" hspace="0" align="bottom"
      border="0"} to set the fence to inside mode.
    - Click the **Overlap Mode** ribbon bar button
      ![](o131234.png){#f131234 .hgdalloutputslinkedgeomediatemplate
      height="32" width="34" vspace="0" hspace="0" align="bottom"
      border="0"} to set the fence to overlap mode.
3.  Press and hold the left mouse button where you want to place the
    first corner point of the fence.
4.  Drag the mouse cursor to where you want to place the opposite
    diagonal corner of the fence, and then release the mouse button.

![light_bulb_icon](light_bulb_icon.png){#f769381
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
| [Using PickQuick to Select Map                                        |
| Objects](using_pickquick_to_select_map_ob.htm){target="_self"}        |
|                                                                       |
| [Unselecting All                                                      |
| Objects](unselecting_all_objects.htm){target="_self"}                 |
|                                                                       |
| [Clearing a Select Set](clearing_a_select_set.htm){target="_self"}    |
+-----------------------------------------------------------------------+
