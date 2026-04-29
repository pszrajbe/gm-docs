### Exporting to an SQL Server Database in GeoMedia Professional and GeoMedia Advantage {#t131509 .heading3}

**Export to SQL Server** (GeoMedia Professional and GeoMedia Advantage)
allows you to export data from any GeoMedia-supported data warehouse to
SQL Server 2005 database for use with the GeoMedia product suite.  This
command is intended for bulk loading large amounts of data into a
database by generating text files that can be used by SQL Server\'s Bulk
Loader application.  It will either create new records or append to
existing records, but it will not update existing records.  If you need
to update existing records, use the **[Output to Feature
Classes](outputting_feature_data_to_warehouses.htm "Outputting Feature Data to Warehouses"){#h131493
.jumptemplate target="_self"}** command. Before using this command, you
must verify that the GeoWorkspace coordinate system is the appropriate
target coordinate system for the data you want to export.\
 \
You select the data to be exported from a treeview of sets of features.
 You can select any mixture of sources for export.\
 \
The **Export to SQL Server** command creates the following files based
on the coordinate system of the GeoWorkspace: *Metadata.sql* script file
(which creates ten metadata tables), *\<Full path of feature in
treeview\>\_\<FeatureName\>\_pre.sql*, *\<Full path of feature in
treeview\>\_\<FeatureName\>.dat*, *\<Full path of feature in
treeview\>\_\<FeatureName\>\_post.sql*, *Export.log*, and *Import.bat*.
Only one *Import.bat* file is created for a given export run. An
*Export.log* file is also generated noting either the cause of the
failures if error conditions arise or the number of features
successfully exported per feature class during the export process.

Error conditions are not reported while **Export to SQL Server** is
running. This is to improve performance and to ensure uninterrupted
exports of large sets of data. Review the *Export.log* file at the
completion of the export to determine if any errors occurred during the
export process.

This command offers the following modes:

- SQL Server Spatial -- SQL Server Spatial format
- GeoMedia -- legacy format, SQL Server non-spatial

You can write the command output in SQL Server native spatial format for
either a projected or non-projected target coordinate system. For a
non-projected target coordinate system, you select the appropriate
spatial reference system from all the supported spatial reference
systems.

- Non-graphic features are exported as features containing no data.
- The export process uses the coordinate system of the map window.
- Spatial filters affect what data is exported.
- *Featureclassname_post.sql* contains insert statements for inserting
  records into the GeoMedia metadata tables and the SQL Server data
  server metadata tables. For a uniqueidentifier column, AUTOINCREMENT
  is set to True (will automatically generate a new GUID for insert
  operations) for the field if it is defined as the primary key.

The export process detects picklist definitions for fields in the data
being exported, and generates additional SQL Server Bulk Loader files to
export the picklist definitions and values.

To export data to SQL Server:

1.  Connect to the existing warehouse from which you want to export
    data.

2.  Verify that the GeoWorkspace coordinate system is the appropriate
    target coordinate system for the data that is to be exported.

3.  Select **Manage Data \> Outputs and Exports** **\> Export to \> SQL
    Server** to open the **[Export to SQL
    Server](export_to_sql_server_dialog_box.htm "Export to SQL Server Dialog Box"){#h131510
    .jumptemplate target="_self"}** dialog box.

4.  Select the appropriate items from the **Features to export**
    treeview.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Holding the cursor
    over an entry displays a tooltip with the geometry type of the
    entry.

5.  Choose one of the available export formats from the **Geometry
    export format** drop-down list.

6.  Choose the appropriate reference system from the **Spatial reference
    system identifier** drop-down list. This is only required when the
    GeoWorkspace is defined with a non-projected GeoWorkspace coordinate
    system.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} This option is
    disabled when the export format selected is GeoMedia, or when either
    of the spatial export formats is selected and the active
    GeoWorkspace coordinate system is projected. When the active
    GeoWorkspace coordinate system is projected, the **Spatial reference
    system identifier** is defined as Projected (SRID 0).

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} When you select a
    **Spatial reference system identifier** for the first time with an
    non-projected GeoWorkspace coordinate system, the following warning
    message is displayed:

    **Verify that the GeoWorkspace coordinate system is identical to the
    selected spatial reference system identifier before proceeding.**

    This warning is also displayed when the default selection is
    restored from session preferences and you have not changed it.

7.  Select the appropriate **Export folder**.

8.  Click **Apply** to export the data.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The following error
    message is displayed when there is no selected **Spatial reference
    system identifier** for a non-projected GeoWorkspace coordinate
    system, and you click **Apply**:

    **Select a spatial reference system identifier that matches the
    GeoWorkspace coordinate system before proceeding.**

9.  Examine the output text files, and modify them if necessary.

10. Run the output script file.

11. Use Bulk Loader to create SQL Server tables and to load the geometry
    and attributes to the SQL Server database.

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
| [Exporting Data to Design                                                    |
| Files](exporting_data_to_design_files.htm){target="_self"}                   |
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
