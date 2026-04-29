## Using the Parallel To Construction Aid {#t131106 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command. The **Parallel To** construction aid allows you to
construct a point that lies on a segment that starts from the last
digitized point and is parallel to a specified feature, or, if the
segment is an arc geometry, this construction aid allows you to
construct a point that is parallel to the tangent at the point where you
selected the feature. The end point of the parallel segment is displayed
dynamically in the map window during a mouse move to reflect the
specified location. You can then click in the map window to return the
point to the command. After the point is placed, the construction aid
returns you to the command from which it was started so that you can
continue your placement or editing workflow.

The **Parallel To** right-click menu allows you to quickly access the
following two actions while using the construction aid:

- **Cancel Construction Aid** - The construction aid ends and the
  controlling command resumes its previous placement and editing.
- **Remove Last Input** - Reverts to the previous step in the
  construction aid workflow and allows you to select another segment.

The shortcut key for this construction aid is "SHIFT+L".

The following workflow shows an example of using **Parallel To** for
inserting a feature.  (This construction aid can also be used with the
**Insert Feature**, **Continue Geometry**, **Redigitize Geometry**,
**Split Feature**, and **Edit Geometry** commands.)

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage).

2.  Select a feature class with linear or area geometry to place.

3.  Digitize a few vertices.

4.  Click the right mouse button to open the **[Insert Feature
    right-click
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}**; then select the **Parallel To**
    construction aid.

5.  Select the segment that you want to be parallel to.

    As the cursor is moved in the map window, a point is shown in
    dynamics parallel to the selected segment of the feature.

6.  *Optional*:  Press Backspace to suspend dynamics and to select a
    different feature.

7.  Click to specify the end point for the parallel segment, to exit the
    construction aid, and to return to the controlling placement or
    editing command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.
