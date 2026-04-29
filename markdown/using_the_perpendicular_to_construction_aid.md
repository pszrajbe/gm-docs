## Using the Perpendicular To Construction Aid {#t131114 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command.  The **Perpendicular To** construction aid allows you to
digitize the next segment of a feature perpendicular to another feature.
Upon selection of this mode, you are prompted to select the non-point
feature to be perpendicular to. You can also snap to an arc in order to
place the next segment perpendicular to the tangent to the arc at the
snap point. As you move the cursor, the segment is drawn in dynamics.
You can snap to any feature along the perpendicular extension at this
point (the vertex is not automatically snapped to the selected feature).
After the segment is placed, the construction aid returns you to the
command from which it was started so that you can continue your
placement or editing workflow.

The **Perpendicular To** right-click menu allows you to quickly access
the following two actions while using the construction aid:

- **Cancel Construction Aid** - The construction aid ends and the
  controlling command resumes its previous placement and editing.
- **Remove Last Input** - Reverts to the previous step in the
  construction aid workflow, and allows you to select another segment.

The shortcut key for this construction aid is key "SHIFT+T".

The following workflow shows an example of using **Perpendicular To**
and **Perpendicular From** for inserting a feature:

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage).

2.  Select a feature class with linear or area geometry to place.

3.  Digitize a few vertices.

4.  Click the right mouse button to display the **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}** [right-mouse
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_2
    .jumptemplate target="_self"}; then select the **Perpendicular To**
    construction aid.

5.  Select the segment you want to be perpendicular to.

    The next segment is drawn in dynamics at a 90-degree angle to the
    selected segment.

6.  Click to place the next vertex at a 90-degree angle to the selected
    segment/arc tangent.

7.  Digitize a few more segments.

8.  Snap to a segment.

9.  Click the right mouse button to display its menu; then select the
    **Perpendicular From** construction aid.

10. Move the cursor.

    The next segment is drawn in dynamics and constrained to be at a
    90-degree angle from the segment/arc snapped to in Step 8.

11. Click to place the vertex.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- You can use **Perpendicular From** at any non-corner point on the
  edge, but for corner or endpoints you should use **Perpendicular To**.
  After digitizing the first point at the corner of the two edges, you
  select **Perpendicular To** and then select which edge to digitize
  perpendicular to/from. You can use **Perpendicular From** for those
  cases where it is clear which segment was being chosen, thus saving an
  extra click.
- Perpendicular placement can also be used to place arcs using the
  tangent line at the snap point on the arc.
- You can press Esc at any stage to exit the construction aid and to
  return to the controlling command.
