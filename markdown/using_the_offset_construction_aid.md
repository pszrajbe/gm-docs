## Using the Offset Construction Aid {#t131120 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command. The **Offset** construction aid allows you to place a
feature offset a specified distance from another feature. Offset places
a temporary feature at a distance specified on the
**[Offset](offset_dockable_control.htm "Offset Dockable Control"){#h131121
.jumptemplate target="_self"}** dockable control from a user-selected
feature. You can then use the **[use existing geometry when
digitizing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
.jumptemplate target="_self"}** option on the **Placement and Editing**
tab or the **Use existing geometry** option on the **Vector \>
[Options](options_toolbar.htm "Options Group in GeoMedia Professional and GeoMedia Advantage"){#h130922
.jumptemplate target="_self"}** group (GeoMedia Professional and
GeoMedia Advantage) to use all or part of the temporary feature to
create a new feature. After the feature is placed, the construction aid
returns you to the command from which it was started so that you can
continue your placement or editing workflow.

The **Offset** right-click menu allows you to select **Cancel
Construction Aid** to end the construction aid and to resume the
previous placement or editing command.

The shortcut key for this construction aid is "SHIFT+O".

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage).

2.  On the **[Insert
    Feature](feature_placement_dockable_contrpro.htm "Feature Placement Dockable Control"){#h131123
    .jumptemplate target="_self"}** dockable control, select the class
    of the feature you want to insert.

3.  Right click to open the **[Insert Feature right-click
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}**.

4.  Select the **Offset** construction aid to display the
    **[Offset](offset_dockable_control.htm "Offset Dockable Control"){#h131121_2
    .jumptemplate target="_self"}** dockable control.

5.  Type the offset value in the field of the dockable control.

6.  Select the existing feature to offset from.

    A temporary offset feature appears around the selected feature at
    the specified offset distance.

7.  Click the **Use existing geometry** button on the **Vector \>
    [Options](options_toolbar.htm "Options Group in GeoMedia Professional and GeoMedia Advantage"){#h130922_2
    .jumptemplate target="_self"}** group to verify that the setting is
    on.

8.  Snap to and click on the first point and last points of the
    temporary feature to copy it to the new feature.

9.  Digitize normally without using the offset.

10. Select **Offset** from the right-click menu to turn on the offset
    construction aid.

    The offset distance field remains populated with the previously
    entered values.

11. Select the next feature to offset from.

    A temporary offset feature appears around the selected feature at
    the specified offset distance.

12. Snap to the first point and last points on the temporary geometry to
    copy the geometry to the new digitized feature.

13. Double click to end.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.
