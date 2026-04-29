## Using the Close Orthogonal Construction Aid {#t131104 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command. The **Close Orthogonal** construction aid allows you to
insert a feature through closing the geometry being digitized by making
its last segment to be perpendicular to its first segment, which may be
trimmed or extended to make the geometry closed. The trimmed or extended
portion of the first segment of the geometry, as well as the projection
line of the last point of the geometry projected onto the first segment
of the geometry, is drawn in dynamics to signal what would be added or
truncated by the insert orthogonal operation before you click to
accept. After the point is placed, the construction aid returns you to
the command from which it was started so that you can continue your
placement or editing workflow.  

The **Close Orthogonal** right-click menu allows you to select **Cancel
Construction Aid** to end the construction aid and to resume the
previous placement or editing command.

The shortcut key for this construction aid is \"Shift +H\".

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.

The following workflow shows an example of using **Close Orthogonal**
for inserting a feature.

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage).
2.  Select a non-point feature class to place.
3.  Select the **Point By Point** placement mode from the **Insert
    Feature** dockable control.
4.  Digitize three line segments to form a rectangular shape without
    closing it.
5.  Right click and select **Close Orthogonal** from the right-click
    menu.
