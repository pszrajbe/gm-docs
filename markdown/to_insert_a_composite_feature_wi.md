## To Insert a Composite Feature with Arcs and Angle Polylines {#t131172 .heading2}

Before using this command, the feature class must have been previously
created.

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage and GeoMedia Essentials).

2.  On the **[Insert
    Feature](feature_placement_dockable_contrpro.htm "Feature Placement Dockable Control"){#h131123
    .jumptemplate target="_self"}** dockable control, select the
    appropriate linear or area feature class.

3.  Select the **Point by Point** (Shortcut \"L\") placement mode.

4.  After placing at least two points, on the **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}** [right-click
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_2
    .jumptemplate target="_self"}, click the **Deflection Angle
    construction aid.**

5.  Enter an angle value between --360 and 360 degrees (or the
    equivalent in the current unit), inclusive, into the **[Deflection
    Angle](deflection_angle_dockable_control.htm "Deflection Angle Dockable Control"){#h131169
    .jumptemplate target="_self"}** dockable control. The default is 0
    degrees or the equivalent in the current unit.

6.  *Optional*:  Check the **Reverse direction** and/or **Reverse
    angle** box(es).

7.  In the map window, enter each point of the geometry.

    The dynamic line is drawn at the specified deflection angle relative
    to the last line segment, relative to the map view, depending on the
    cursor location.

8.  Press Esc to exit the **Deflection Angle** construction aid.

9.  Continue placing points to place more segments.

10. Enter each point of the geometry.

11. Switch to an arc placement mode: **Arc by Start, End, Point on
    edge** (shortcut \"A\") or **Arc by Start, Point on edge, End**
    (shortcut \"R\").

    The first point of the arc is automatically placed on the last point
    of the previous geometry.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Unless the arc is
    the first geometry you have placed in the feature, you do not have
    to place the start point because the last vertex placed is used as
    the start point.

12. Switch back to **Point by Point** placement mode.

    The first point of the new polyline geometry is automatically placed
    on the last point of the previous complete arc geometry.

13. When the geometry is complete, double click in the map window to end
    the feature.
