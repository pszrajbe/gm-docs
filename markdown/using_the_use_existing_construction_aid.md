## Using the Use Existing Construction Aid {#t131162 .heading2}

Construction aids provide a way of calculating or constructing a
geometry for some placement or editing commands without having to exit
the command. The **Use Existing** construction aid allows you to
digitize the next segment of a feature using existing geometry. This is
useful when two features share all or part of a boundary because you do
not have to redigitize the entire boundary between features. You can
click two points along the existing geometry, and all the vertices
between those points are copied to the feature being placed. This
ensures clean data without slivers or gaps. This construction aid
differs from the **Use existing geometry when digitizing** option on the
**[Placement and
Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
.jumptemplate target="_self"}** tab or the **Vector \>
[Options](options_toolbar.htm "Options Group in GeoMedia Professional and GeoMedia Advantage"){#h130922
.jumptemplate target="_self"}** group (GeoMedia Professional and
GeoMedia Advantage) in the following two important ways:

- The construction aid is active for only the next vertex placed, after
  which the previous placement mode is resumed. When the option is on,
  it applies to every snapped vertex as long as it is on. You must turn
  the option off in order to cancel its effect.
- The **Use existing geometry when digitizing option** highlights the
  geometry between the last vertex and the cursor snap point on every
  mouse move, which can cause significant display delays with geometries
  containing many vertices. The temporary placement mode highlights the
  geometry between the first point and the second point one time (once
  the second point is entered), and it maintains the highlight until the
  third data point is entered to accept the geometry. This allows the
  cursor to be moved without any display delays.

The **Use Existing** right-click menu allows you to select **Cancel
Construction Aid** to end the construction aid and to resume the
previous placement or editing command.

The shortcut key for this construction aid is \"U\".

The following workflow shows an example of using **Use Existing** for
inserting a linear or area feature:

1.  Select **Home \> Edit \> Insert** \> **Insert Feature** or **Vector
    \> Feature \> Insert \> Insert Feature** (GeoMedia Professional), or
    **Home \> Edit \> Insert** or **Vector \> Feature \> Insert
    Feature** (GeoMedia Advantage).

2.  Select a feature class to place.

3.  Place a point on a linear or area feature.

4.  Select the **Use Existing Geometry** construction aid from the
    **[Insert
    Feature](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946
    .jumptemplate target="_self"}** [right-click
    menu](insert_feature_right_mouse_menu.htm "Insert Feature Right-Click Menu"){#h130946_2
    .jumptemplate target="_self"}.

    If the previous vertex is snapped to a single feature, that feature
    is highlighted. Go to Step 6. Otherwise, the previous vertex is
    snapped to multiple features, so the **PickQuick** dialog box is
    displayed.

5.  Select the feature whose geometry will be used.

    The selected feature is highlighted.

6.  Place the next point on the highlighted coincident feature.

    The point is constrained to the coincident feature, and the geometry
    from the first point to the second point is highlighted.

7.  Click another point to accept the highlighted geometry.

    The line segment is placed, the construction aid ends, and you are
    returned to the **Insert Feature** command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can press Esc at any stage to
exit the construction aid and to return to the controlling command.
