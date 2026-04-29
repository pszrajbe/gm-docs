### Displaying Geometry Information in GeoMedia Professional {#t131266 .heading3}

Use **Geometry Information** (GeoMedia Professional) to display and to
edit information about the geometry of individual features in a
warehouse (for example, the geometry type of a feature, whether a
feature consists of more than one geometry, and the coordinate values
for individual vertices). This information is useful in determining the
best way to fix a problem uncovered in the validation process that may
not be obvious from looking at the feature itself.\
 \
The right-click editing menu lets you edit the selected geometry in the
treeview of the **[Geometry
Information](geometry_information_dialog_box.htm "Geometry Information Dialog Box"){#h131267
.jumptemplate target="_self"}** dialog box, and is available only if the
selected feature is from a read-write warehouse.  For each valid edit
operation, change is written to the database and all the associated
views are refreshed to reflect the change.\
 \
This command honors the **Maintain coincidence** option on the
**[Placement and
Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
.jumptemplate target="_self"}** tab of the **Options** dialog box.  If
this option is checked and a vertex of geometry is selected in the
treeview, the command highlights all the other geometries that are
coincident with the selected vertex.  If a coincident vertex is deleted,
this vertex is deleted from all the editable coincident geometries.\
 \
To use this command, you must have at least one read-only or read-write
warehouse connection, an active map window or data view, and only one
feature in a select set.  This command lets you perform the following:

- Determine the geometry type of a feature, for example, a polyline,
  two-point line, arc, polygon boundary, or hole in a polygon.
- Determine if a feature consists of more than one geometry.  For
  example, a feature can be a composite geometry made up of a polyline
  and an arc.
- Determine the order in which vertices are stored.
- Display the coordinate values for individual vertices.
- Display all arc parameters.
- Change the order of geometries within a collection or the holes
  collection of a boundary geometry.
- Reverse a polyline or composite polyline, or arc or line geometry.
   The polyline or composite polyline can be either a standalone
  geometry or a constituent geometry of a geometry collection.
- Delete a geometry that is part of a geometry collection or the holes
  collection of a boundary geometry.
- Delete a vertex within a polyline, composite polyline, polygon,
  boundary, or composite polygon.

To Display and To Edit Geometry Information

1.  Select a feature in a map window or a data window.

2.  Select **Home \> Properties and Information \> Geometry**.

3.  Expand the geometry in the treeview of the **[Geometry
    Information](geometry_information_dialog_box.htm "Geometry Information Dialog Box"){#h131267_2
    .jumptemplate target="_self"}** dialog box.

4.  Select the appropriate geometry to display its values and to
    highlight it in the map window.

5.  *Optional:*  Click the right mouse button to open the **[Geometry
    Information](geometry_information_right_mouse_menu.htm "Geometry Information Right-Click Menu"){#h131271
    .jumptemplate target="_self"}** [right-click editing
    menu](geometry_information_right_mouse_menu.htm "Geometry Information Right-Click Menu"){#h131271_2
    .jumptemplate target="_self"}; then make the appropriate edits.

    For each valid edit operation, change is written to the database and
    all the associated views are refreshed to reflect the change.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can also
    perform deletes by pressing the DELETE key.

6.  *Optional:* Click **Options** to open the geometry
    **[Options](geometry_options_dialog_box.htm "(Geometry) Options Dialog Box"){#h131269
    .jumptemplate target="_self"}** dialog box and to change the map
    window and coordinate displays.

7.  *Optional:* Click **Color** to change the highlight color.

8.  *Optional:* Select an appropriate weight from the **Weight**
    drop-down list to change the highlight weight.

9.  *Optional:* Select the **Display height** check box to display the Z
    values on point geometries (when this option is *not* selected, Z
    values are not displayed).

10. *Optional:* Select the **Display vertical** check box to display
    coordinate values vertically under the point geometry (when this
    option is *not* selected, the coordinate values are displayed
    horizontally).

11. *Optional:* Select the appropriate coordinate display option,
    **Geographic** or **Projection**.

12. Repeat Steps 4 and 11 until the appropriate results display.

13. Click **Close** to dismiss the dialog box.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Features and                                                         |
| Categories](features_and_categories.htm){target="_self"}              |
|                                                                       |
| [Working with Feature                                                 |
| Classes](working_with_feature_classes.htm){target="_self"}            |
|                                                                       |
| [Working with Categories](131657.htm){target="_self"}                 |
|                                                                       |
| [Registering Data and Digitizing Features in GeoMedia Professional    |
| and GeoMedia Advantage](131658.htm){target="_self"}                   |
|                                                                       |
| [Analyzing Geometry](analyzing_geometry.htm){target="_self"}          |
|                                                                       |
| [Working with Queued Edit](131787.htm){target="_self"}                |
|                                                                       |
| [Searching for Features](131789.htm){target="_self"}                  |
|                                                                       |
| [Using Styles](131800.htm){target="_self"}                            |
+-----------------------------------------------------------------------+
