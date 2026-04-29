## To Insert a Feature {#t131132 .heading2}

Before using this command, the feature class must have been previously
created.

1.  Activate the map window in which you want to insert a feature.

    If you want to enter attributes for the new features as you place
    them, select the **Display Properties dialog for new features**
    option on the **[Placement and
    Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
    .jumptemplate target="_self"}** tab of the **Options** dialog box.
    (You can also select **Options** from the **Insert Feature**
    dockable control once the **Insert Feature** command is active.)

    OR

    To digitize without entering attribution, verify that this option is
    not selected.

2.  Click **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage and GeoMedia Essentials).

3.  On the **[Insert
    Feature](feature_placement_dockable_contrpro.htm "Feature Placement Dockable Control"){#h131123
    .jumptemplate target="_self"}** dockable control, select the class
    of the feature you want to insert.

4.  In the map window, do one of the following:

    - If the feature is a
      [point](javascript:toggleInline('131091') "point geometry"){#h131091
      .expandinginlinetemplate target="_self"}[ A single dot on a map
      that represents the location of a feature.]{#d131091
      .expandinginline style="display:none"} feature, select the
      placement mode from the drop-down list, and click the point where
      you want to place the feature.
    - If the feature is a
      [linear](javascript:toggleInline('130914') "linear geometry"){#h130914
      .expandinginlinetemplate target="_self"}[ A line on a map that
      represents the location of a feature.]{#d130914 .expandinginline
      style="display:none"} feature, select the placement mode from the
      drop-down list, and click the first point; continue placing
      points, and then double click to complete placement (the double
      click does not place a point). You can also use stream digitizing
      to place the linear feature by pressing the left mouse button and
      dragging the cursor to place the geometry. You can also switch
      between the placement modes for linear features and any of the arc
      modes when you are placing linear geometry. Double click to end
      the digitizing.
    - If the feature is an
      [area](161982.htm#o131094 "area geometry"){#h131093 .jumptemplate
      target="_self"} feature, select the placement mode from the
      drop-down list, and click the first point; continue placing
      points, and then double click to complete placement (the double
      click does not place a point). You can also use stream digitizing
      to place the linear feature by pressing the left mouse button and
      dragging the cursor to place the geometry. You can also switch
      between any of the placement modes for area features and any of
      the arc modes when you are placing area geometry. Double click to
      end the digitizing.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}

    - You can place additional geometries in a given compound feature by
      pressing CTRL while double clicking to end the placement of each
      geometry component of the feature.
    - You can use any of the available construction aids to assist in
      digitizing by clicking the right-click menu and selecting the
      appropriate construction aid. For more information, see the [Using
      Construction
      Aids](using_construction_aids.htm "Using Construction Aids in GeoMedia Professional and GeoMedia Advantage"){#h130942
      .jumptemplate target="_self"} topic.
    - You can enable or disable self-snapping during placement by
      checking or unchecking **Allow Snap to Same Feature** on the
      **Insert Feature** right-click menu.

5.  If the **Display Properties dialog for new features** option on the
    **Placement and Editing** tab of the **Options** dialog box is
    selected, enter the attributes for the new feature in the
    **[Properties](attributes_tab00000174.htm "Attributes Tab (Properties Dialog Box)"){#h131133
    .jumptemplate target="_self"}** dialog box; then click **OK**. (The
    **Properties** dialog box will appear if there are required
    attributes in the new feature being created, regardless of the
    option setting.)

    OR

    If the **Display Properties dialog for new features** option is not
    selected, you can continue digitizing another instance of the
    feature class.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If one of the break
    options on the **Placement and Editing** tab is selected and you
    cancel out of the **Properties** dialog box after entering changes,
    you must specify whether all changes will be discarded or only the
    current changes. If you choose to discard the current changes, the
    current changes are discarded, and the command continues to the next
    feature in the select set. **Discard All** discards all subsequent
    changes and exits the command.

6.  If the **Copy attributes from previous feature** option on the
    **Placement and Editing** tab of the **Options** dialog box is
    selected, you can place another feature in the same feature class,
    and the attributes from the first feature will be copied to the
    second feature.

7.  After you are finished placing feature instances, if you have chosen
    not to display the **Properties** dialog box for a new feature,
    enter the attribute values for the new features through the data
    window.

To Insert a Feature by Length

1.  Select **Insert \> Feature**.
2.  Select a non-point feature class to place.
3.  Digitize a few segments/arcs.
4.  Right click to open the **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}** [right-click
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_2
    .jumptemplate target="_self"}.
5.  Select **Segment Length Constraint**.
6.  Click the **Lock** button if it is not already pressed down; then
    type a length value in the **Length** field of the **Segment Length
    Constraint** pop-up dockable control.
7.  Move the cursor around, and notice that the dynamic segment/arc is
    displayed with the locked length rather than being attached to the
    cursor.
8.  Click to accept and to place the segment/arc with the locked length.

Inserting a Feature with Arc Tangency

1.  Select **Insert \> Feature**.
2.  Select a feature class with linear or area geometry to place.
3.  Select the **Point By Point** placement mode from the **[Insert
    Feature](insert_feature_dockable_control.htm "Insert Feature Dockable Control"){#h131089
    .jumptemplate target="_self"}** [dockable
    control](insert_feature_dockable_control.htm "Insert Feature Dockable Control"){#h131089_2
    .jumptemplate target="_self"}.
4.  **Digitize a few line segments.**
5.  Select **Arc Tangency Constraint** from the **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_3
    .jumptemplate target="_self"}** [right-click
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_4
    .jumptemplate target="_self"} to turn it on (indicated by a
    checkmark beside the menu entry) if it is not already on.
6.   Select the **Arc By Start, End, Point On Edge** placement mode;
    then move the cursor.
7.  Click to place the tangent arc being dynamically displayed.
8.  Move the cursor in the map window.
9.  Click to place the tangent arc being dynamically displayed.
10. Select the **Point By Point** placement mode.
11. Move the cursor in the map window.
12. Click to place the tangent line being dynamically displayed.
13. Select **Arc Tangency** from the right-click menu to turn it off.
14. Select **Arc By Start, End, Point On Edge** placement mode.
15. Digitize a regular arc in **Arc By Start, End, Point On Edge**
    placement mode.
