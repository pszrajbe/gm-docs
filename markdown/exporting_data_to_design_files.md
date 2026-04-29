### Exporting Data to Design Files {#t131472 .heading3}

Use **Manage Data \> Outputs and Exports \> Export to \> Design File**
to export the primary geometry field of multiple feature
classes/queries, including categories and reference features, and
attribute-linkage data from any read-write or read-only warehouse
connection into design file (*.dgn*) format.  This format can be either
MicroStation V7 or MicroStation V8.  This command writes the selected
features to the design files (new, append, or overwrite) that you
specify.  Writing to a new file requires a graphic seed file to write
the required header information in the creation of the output design
files, which provides the coordinate system for the output files.  With
this command, you can export multiple features from multiple sources
(features can be exported from feature classes, queries, reference
features, and/or categories in the same export session).  **Append**
lets you output several features to the same design file.\
\
When exporting to MicroStation V8 format, data is transformed using the
GeoWorkspace coordinate system. To avoid any potential shifts in the
exported data, ensure that the **Storage Space** tab settings of the
GeoWorkspace coordinate system match those of the V8 seed file. To
review the settings of the seed file, open the V8 seed design (.*dgn*)
file using the GeoMedia **Define Coordinate System File Utility**.

Some MicroStation V7 files may contain an actual projection (type 56)
element. If a projection is found when exporting to V7 format, GeoMedia
will transform the exported data into the target projection. Again, to
avoid potential data shifts, ensure that the **Storage Space** settings
of the GeoWorkspace match those of the V7 seed file. If no projection is
found, exported data is transformed using the GeoWorkspace coordinate
system. Version 7 MicroStation design files are integer based and have a
limited area of addressable XY and Z locations. Therefore, the
*seed.dgn* file should have appropriate working unit and global origin
assignments before exporting that allow a direct mapping of the X, Y,
and Z values to the exported design file. A 3D Seed is required if you
are attempting to preserve Z values from GeoMedia into the exported
design file.

When exporting, a GeoMedia Coordinate System (.*csf*) file representing,
the coordinate system used for the export transformation is generated in
the same folder as the output file(s)

This command lets you export different sets of features to different
files in the same export session.  You can also assign the symbology
(graphic and text properties) individually based on the geometry type to
all the selected features; otherwise, the default values are taken. 

To export to a design file, saving the grid settings:

1.  Connect to an existing warehouse from which data is to be exported.

2.  Select **Manage Data \> Outputs and Exports \> Export to \> Design
    File**.

3.  On the **General** tab of the **[Export to Design
    File](export_to_design_file_dialog_box.htm "Export to Design File Dialog Box"){#h131473
    .jumptemplate target="_self"}** dialog box, select the appropriate
    export format.

4.  Select the appropriate output file option.

5.  For the **Use feature class or query name as output design file
    name** option, browse for the appropriate output folder in the
    **Folder** field.

    OR

    For the **Output all feature classes to a single design file**
    option, browse for the appropriate output filename in the
    **Filename** field.

6.  Check the **Append to existing design files** check box to append
    all existing files.  When unchecked, the existing files are
    overwritten.

7.  In the **Graphic seed file name** field, type or select the name of
    the seed file to be used in the creation of the output design files.
     (You must provide the complete path to the seed file that you want
    to use as the starting point of the output design file.)

8.  For text or symbols only, type or select the resource filename
    (*.rsc*) in the **Resource file name** field.

9.  *Optional:*  To export points as cells, type or select the filename
    in the **Cell library name** field.

10. Select the **Criteria** tab; then select the appropriate items from
    the **Select features to export** treeview.

11. Set the appropriate graphic properties for each of the selected
    features.

12. *Optional:*  Click **Attributes**, then check the **Add linkage**
    check box on the **Attributes** dialog box.

13. Type the appropriate value in the **Entity number** field.

14. Select the appropriate value from the **Linkage type** drop-down
    list.

15. Select the appropriate value from the **Occurrence number**
    drop-down list; then click **OK** on the **Attributes** dialog box
    to save the linkage values for the selected feature.

16. Click **Add** to add the selected features to the **Features to
    export** grid with the graphic properties assigned in Step 12, or if
    none were assigned, with the default values.

17. *Optional:*  Select a feature in the **Features to export** grid;
    then click **Remove** to remove it from the grid.

18. *Optional:*  Click **Save As**; then select or type the appropriate
    filename to save the settings to.

19. Click **Apply** to start the export process.

    All the features are exported from the **Features to export** grid,
    with the settings in the grid.

    If the design file already exists, and if the **Use feature class or
    query name as output design file name** option is selected, all the
    features from the grid are exported to their respective design files
    into the specified folder.

    If the design file already exists, and if the **Append to existing
    output files** check box is checked, the existing design files are
    appended.  If unchecked, the existing files are deleted, and a new
    design file with the same name is created using the specified seed
    file.  In the latter case, you will receive a warning message.

    If a new filename was entered with the **Output all features to a
    single design file** option, the design file is created using the
    seed file specified and opened for export.

    The message **Export complete** is displayed once all the selected
    features are exported.  The **Export to Design File** dialog box is
    not dismissed, and all the output files are closed.

``` preformatted-small
```

To export to a design file without saving the grid settings

1.  Connect to an existing warehouse from which data is to be exported.

2.  Select **Manage Data \> Outputs and Exports \> Export to \> Design
    File**.

3.  Set the appropriate items on the **General** tab of the **[Export to
    Design
    File](export_to_design_file_dialog_box.htm "Export to Design File Dialog Box"){#h131473_2
    .jumptemplate target="_self"}** dialog box.

4.  On the **Criteria** tab, select the appropriate items from the
    **Select features to export** treeview.

5.  *Optional:*  Change the graphic properties.

6.  Click **Add** to add the feature to the **Features to export** grid
    with the specified properties.

7.  Repeat Steps 3-6.

8.  Click **Apply** to export the items in the grid.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can select
    multiple items and add them to the grid together.  In this case,
    they all get the default properties.

``` preformatted-small
```

To export to a design file, loading the grid settings

1.  Connect to an existing warehouse from which data is to be exported.

2.  Select **Manage Data \> Outputs and Exports \> Export to \> Design
    File**.

3.  Set the appropriate items on the **General** tab of the **[Export to
    Design
    File](export_to_design_file_dialog_box.htm "Export to Design File Dialog Box"){#h131473_3
    .jumptemplate target="_self"}** dialog box.

4.  On the **Criteria** tab, select the appropriate items from the
    **Select features to export** treeview.

5.  Click **Load**; then select the appropriate settings filename to
    load.

    The settings are loaded, and all the matching features are added to
    the grid with the respective settings from the settings file.

6.  Select a feature.

    If the feature name is already added to the grid, the graphics
    properties are updated to reflect these settings.

7.  Click **Apply** to export the items in the grid.

At this point you can edit the contents of the grid by selecting the
feature in the treeview (not the grid) and modifying the properties.
 The modifications are automatically reflected in the grid.  You do not
have to click **Add** again to update the grid.  The grid reflects the
current setting of the particular feature.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If you select a 3-D seed file, then the output will be 3-D. If you
  choose a 2-D seed file, then the output will be 2-D. Several seed
  files are delivered with the product in the *\<drive\>\\Program Files
  (x86)\\Hexagon\\GeoMedia Professional\\Templates\\ExportToDGN* folder.
   The MicroStation V7 seed files each contain a type 56 elem*e*nt that
  defines the coordinate system information (projection, geodetic datum,
  and so forth) for that seed file. *Seedgeo.dgn* is defined as a 2-D
  Geographic coordinate system with a WGS84 geodetic datum (which
  matches the default GeoWorkspace coordinate system), and
  *seedzgeo.dgn* is a 3-D version of this file. *Seedprj.dgn* is defined
  as a 2-D Projected (Cylindrical Equirectangular) coordinate system
  with a WGS84 geodetic datum, and *seedzprj.dgn* is a 3-D version of
  this file. **Seedgeo_v8.dgn** is defined as a 2-D geographic
  coordinate system with a WGS84 geodetic datum (which matches the
  default GeoWorkspace coordinate system) for MicroStation V8.
   **Seedprj_v8.dgn** is defined as a 2-D projected (Cylindrical
  Equirectangular) coordinate system with a WGS84 geodetic datum for
  MicroStation V8.

- If a coordinate system (Type 56 element) has not been defined for the
  seed file used, the output design file will be created in the same
  coordinate system as the current GeoWorkspace. In this case,
  GeoWorkspace double-precision geometry coordinates will be copied
  (after rounding off) to the integer UORs of resultant design file
  graphic elements, so it is important to have the GeoWorkspace Storage
  Space resolution set appropriately so no great loss of precision in
  the data will occur (select **Home \> Properties and Information \>
  Coordinate System \> Storage Space** tab). For example, if a seed file
  with no type 56 element is used, and if the GeoWorkspace horizontal
  resolution is set to "1 meter", then the resultant design file graphic
  elements could have no finer precision than 1 meter (if this is
  unacceptable, a horizontal resolution of "1 cm" could be chosen
  instead).

  While exporting to MicroStation V7 format, in transforming the data
  from a GeoWorkspace to a seed file, the command performs the following
  workflow in the absence of a type-56 element in the seed file:

  - Uses the type-9 element (design file header) of the seed file, which
    is always present irrespective of whether the type-56 element is
    present or not.
  - Gets Master Units (mu), Sub Units (su), and Positional Units (pu)
    from the type-9 element, and sets up storage parameters accordingly.
  - Sets the projection algorithm to undefined, which the legacy code
    calls rectangular grid.
  - Sets the horizontal/vertical resolution based on the master unit
    (mu) of the seed file.

  Using this information, the command makes the required transformation
  equation to transform GeoWorkspace coordinates to the corresponding
  seed file.  Because the projection is undefined or rectangular grid,
  no transformation actually takes place, but the conversion of
  coordinate values to their corresponding UOR equivalents occurs.  This
  is actually a scaling activity resulting in less precise data,
  sometimes, because of the rounding off activity to make UORs.

+------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                     |
|                                                                              |
| [Warehouses](131438.htm){target="_self"}                                     |
|                                                                              |
| [Creating a Warehouse](creating_a_warehouse.htm){target="_self"}             |
|                                                                              |
| [Connecting to a Warehouse](connecting_to_a_warehouse.htm){target="_self"}   |
|                                                                              |
| [Editing a Warehouse                                                         |
| Connection](editing_a_warehouse_connection.htm){target="_self"}              |
|                                                                              |
| [Defining and Managing Spatial                                               |
| Filters](defining_and_managing_spatial_filters.htm){target="_self"}          |
|                                                                              |
| [Designating Spatial Filter Reference                                        |
| Features](designating_spatial_filter_reference_features.htm){target="_self"} |
|                                                                              |
| [Managing Warehouse Images](managing_warehouse_images.htm){target="_self"}   |
|                                                                              |
| [Exporting Data to AutoCAD](exporting_data_to_autocad.htm){target="_self"}   |
|                                                                              |
| [Exporting Data to File Geodatabase](658838.htm){target="_self"}             |
|                                                                              |
| [Exporting to GML](exporting_to_gml.htm){target="_self"}                     |
|                                                                              |
| [Exporting Data to MapInfo Interchange                                       |
| Format](exporting_data_to_mapinfo_interc.htm){target="_self"}                |
|                                                                              |
| [Exporting to an Oracle Object Model Database in GeoMedia Professional and   |
| GeoMedia Advantage](exporting_to_an_oracle_object_mo.htm){target="_self"}    |
|                                                                              |
| [Exporting Data to                                                           |
| Shapefiles](exporting_data_to_shapefiles.htm){target="_self"}                |
|                                                                              |
| [Exporting to an SQL Server Database in GeoMedia Professional and GeoMedia   |
| Advantage](exporting_to_an_ms_sql_server_da.htm){target="_self"}             |
|                                                                              |
| [Feature Caching - Explained](460217.htm){target="_self"}                    |
|                                                                              |
| [Feature Caching - Process](660834.htm){target="_self"}                      |
|                                                                              |
| [Feature Caching - Batch Publishing](661261.htm){target="_self"}             |
|                                                                              |
| [Outputting to GeoTIFF in GeoMedia                                           |
| Professional](outputting_to_geotiff.htm){target="_self"}                     |
|                                                                              |
| [Outputting Feature Data to                                                  |
| Warehouses](outputting_feature_data_to_warehouses.htm){target="_self"}       |
+------------------------------------------------------------------------------+
