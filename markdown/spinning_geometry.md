###### Spinning Geometry in GeoMedia Professional and GeoMedia Advantage {#t444471 .heading6}

**Spin** (GeoMedia Professional and GeoMedia Advantage) allows you to
spin individual graphic text or oriented point geometries (or sets of
geometries) within a geometry collection.  For a composite text
collection, this provides the ability to spin individual letters.
 During spin, the angle shown in the status bar is in the unit and
precision set on the **Units and Formats ([Units and Formats Tab in
GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
System** dialog box; but if you snap the cursor to some feature, the
actual angle is shown, ignoring the precision setting.

You can select the command first and then the geometry to be spun, or
vice versa.  In action-object mode (when you select the command before
the geometry), this command remains active after a spin is complete so
that you can select and spin additional features.  With the **Spin**
command, you can spin the features with an **Absolute** angle mode or a
**Relative** angle mode.  You can end this command with Esc, by
selecting **Exit** from the **Spin** right-click menu, or by starting
certain other commands.

When the **Spin** command is active, you can access a right-mouse menu.
There are two commands on the **Spin** right-mouse menu: **Exit** and
**Cancel Spin**.  Select **Cancel Spin** to cancel the spin while the
command remains active.  Selecting **Exit** exits the command.  If a
spin has begun, you will be prompted to confirm the exit.

1.  Select the point symbol or text that you want to spin from either
    the map or data window. If you select it from the data window, be
    sure to click the map-window title bar to make the map window
    active.

2.  Select **Vector \> Geometry \> Spin**.

    An origin handle displays for each selected label or point symbol.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the select set
    contains a text collection, you will be prompted to select
    individual items from the collection by holding \<Ctrl\> and then
    clicking the handle of the item.  Using the \<Ctrl\> key,  you can
    select multiple items in the collection.  Only the collection items
    selected while holding the \<Ctrl\> key will be spun.

3.  *Optional*:  On the **[Spin
    Geometry](spin_geometry_dockable_control.htm "Spin Geometry Dockable Control"){#h131628
    .jumptemplate target="_self"}** dockable control, select the
    appropriate spin option, **Relative** or **Absolute**.

4.  Click the origin handle of the item to be spun.

    As you position the cursor over the origin handle, the cursor
    changes to show the active-spin cursor.  After clicking on the
    origin handle, the cursor is changed back to the previous cursor.
     The active object displays a baseline and a reference line from the
    origin handle.

5.  Click to accept the angle.

    OR

    Type the appropriate value in the **Angle** field of the **Spin
    Geometry** dockable control.

    The display is updated once you establish the active angle.

To Select and Spin Features After the Spin Command is Active

1.  Select **Vector \> Geometry \> Spin**.

2.  *Optional*:  On the **[Spin
    Geometry](spin_geometry_dockable_control.htm "Spin Geometry Dockable Control"){#h131628_2
    .jumptemplate target="_self"}** dockable control, select the
    appropriate spin option, **Relative** or **Absolute**.

3.  Move the cursor over the point or text feature to highlight it; then
    click the feature.

    The feature is shown in dynamics. 

    If the selected feature is not a text collection, this click selects
    the feature and also defines the base point for spinning.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the selected
    feature is either a point collection or a text collection, you will
    be prompted to select individual items from the collection by
    holding \<Ctrl\> and then clicking the handle of the item.  Using
    the \<Ctrl\> key,  you can select multiple items in the collection.
     Only the collection items selected while holding the \<Ctrl\> key
    will be spun.

4.  If the selected feature is not a text or point collection, select a
    base point about which to spin the feature(s) by snapping to an
    existing feature.  If the feature is a text or point collection, go
    to Step 5.

5.  Move the mouse cursor to display the feature(s) spinning in dynamics
    about the base point.

    Snap glyphs are displayed as the mouse moves over the existing
    feature(s).  

6.  Click to accept the angle.

    The feature is spun.  The command remains active, and you are
    prompted to select a feature.

7.  Continue selecting features to spin or end the command by pressing
    Esc or **Exit** from the right-mouse menu.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The **Spin** command is available only when a map window is active.
- You must have an open
  [read-write](javascript:toggleInline('130932') "read-write"){#h130932
  .expandinginlinetemplate target="_self"}[ A warehouse connection that
  allows you to view, analyze, and change the data.]{#d130932
  .expandinginline style="display:none"}
  [warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
  .expandinginlinetemplate target="_self"}[ Source of geographic data
  for the software.]{#d130799 .expandinginline style="display:none"}
  [connection](javascript:toggleInline('130801') "connection"){#h130801
  .expandinginlinetemplate target="_self"}[ The link between a
  GeoWorkspace and a warehouse.]{#d130801 .expandinginline
  style="display:none"} to use this command.
- The origin handle for a label feature is in a position which
  corresponds to the alignment setting for the label. The origin handle
  for a point symbol is the center of the point symbol.
- You can also access the **Spin** command by clicking the **Spin**
  button on the toolbar after selecting one or more labels and/or point
  symbols.
- You can spin multiple labels and point symbols.
- You can spin single, multiple, or entire label and point symbol
  feature classes. Selected labels and point symbols can belong to
  different feature classes.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Spinning Geometry](spinning_geometry_gmp.htm){target="_self"}        |
|                                                                       |
| [Spinning Geometry in GeoMedia                                        |
| Essentials](444473.htm){target="_self"}                               |
+-----------------------------------------------------------------------+
