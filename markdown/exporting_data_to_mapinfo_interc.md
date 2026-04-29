### Exporting Data to MapInfo Interchange Format {#t131489 .heading3}

Use **Manage Data \> Outputs and Exports \>Export to \> MapInfo
Interchange Format** to export feature data from any read-write or
read-only warehouse connection into MapInfo export MIF format. You can
create a new MapInfo file, but you cannot append to (or edit) an
existing one. The selected feature class will be written to the .*mif*
and *.mid* files in the specified folder.\
 \
After using this command, you must use the Import command in MapInfo in
order to use the output created from **Export to MapInfo Interchange
Format**.

1.  Connect to an existing warehouse from which data is to be exported.

2.  Select **Manage Data \> Outputs and Exports \> Export to \> MapInfo
    Interchange Format**.

3.  Specify the feature class or query to be exported using the
    **Features to export** drop-down list on the **[Export to MapInfo
    Interchange
    Format](export_to_mapinfo_interchange_fo.htm "Export to MapInfo Interchange Format Dialog Box"){#h131490
    .jumptemplate target="_self"}** dialog box.

4.  Specify the name of the file that the data will be exported to.

5.  Select the appropriate **Export geometry data in** coordinates
    option.

6.  Click **Apply**.

    If you have selected an existing output MapInfo file, you will be
    prompted to specify whether you want to replace the existing file.
    If a new filename was entered, a new MapInfo file is created.

    The following message appears after export: \"Selected feature class
    exported.\"

7.  If you select the **GeoWorkspace coordinates** option and the
    GeoWorkspace coordinate system base storage type is not Geographic
    or the horizontal storage unit is not in terms of 1 decimal degree
    (using geodetic datum \"WGS84\" with no shifts), enter the
    coordinate system information in the *.mif* file. For example, if
    the coordinates are in meters, the coordinate system is projected,
    and the projection algorithm is \'State Plane Coordinate System 1983
    (102 -- Alabama West)\' using the datum North American 1983, then
    the coordinate system information should be set to \"CoordSys Earth
    Projection 8, 74, \"m\", -87.5, 30.0, 0.9999333333, 600000, 0\".

Different feature classes/queries can be exported by selecting the
feature class/query and then clicking **Apply** in a single session.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- A MapInfo Interchange Format file (MIF) is an editable text file that
  contains a section for defining the coordinate system. The **Export to
  MapInfo Interchange Format** command does not populate this section.
  If no coordinate system is specified in the .*mif* file, MapInfo
  assumes that the coordinate system is Geographic with degrees as the
  unit. If your GeoWorkspace was set to a different coordinate system
  during the export process, you must enter the correct coordinate
  system information in the *.mif* file before importing it into
  MapInfo. The **Export to MapInfo Interchange Format** command in such
  a case will create a GeoMedia .*csf* file containing the coordinate
  system information of the exported data with the same root name as the
  output *.mif* file that you can use as a reference when creating the
  coordinate system entry in the .*mif* file. See the MapInfo
  documentation for information on the *.mif* format and how to populate
  the coordinate system information.
- **Export to MapInfo Interchange Format** generates MIF and MID files
  that are compatible with MapInfo Professional 4.5.
- Simple arcs will be exported as arcs. However, arc geometry will be
  stroked when present in compound features and will be exported.
- MapInfo does not support point collection geometries, so each point is
  exported as an individual feature. The attributes of the entire
  collection will be replicated for each exported point of the
  collection.
- The MapInfo interchange file format does not support *gdbmemo* field
  types. **Export to MapInfo Interchange Format** exports these fields
  as normal character type, and they are truncated to 254 characters.
- Hypertext is treated as normal character type and is truncated to 254
  characters.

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
