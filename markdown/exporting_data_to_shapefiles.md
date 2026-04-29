### Exporting Data to Shapefiles {#t131506 .heading3}

Use the **Export to Shapefile** command to export feature data (geometry
and attributes) from any read-write or read-only warehouse connection
into shapefile format. You can select any mixture of feature classes,
queries, categories, and reference features, across any number of
connections. This command outputs dBase IV version 2.0 and ArcView
version 3.0 compatible files.

The coordinate system of the exported shapefile is determined by the
GeoWorkspace coordinate system with the storage center shifted to (0,0)
and the horizontal resolution adjusted to one storage unit of measure.
You can use the **GeoWorkspace Coordinate System** command to change the
GeoWorkspace coordinate system to export to any coordinate system you
want. See [Defining a Coordinate System for a
GeoWorkspace](defining_a_coordinate_sy00000042.htm "Defining a Coordinate System for a GeoWorkspace"){#h130824
.jumptemplate target="_self"}. For each selected non-empty feature class
or query, GeoMedia's coordinate system file (*\<feature class
name\>.csf*) and Esri's projection file (*\<feature class name\>.prj*)
are written to the output folder.

For each feature class/query, the following output files are created
during export:

- *\<FeatureclassName\>/\<QueryName\>.shp*
- *\<FeatureclassName\>/\<QueryName\>.shx*
- *\<FeatureclassName\>/\<QueryName\>.dbf*
- *\<FeatureclassName\>/\<QueryName\>.csf*
- *\<FeatureclassName\>/\<QueryName\>.prj*
- *\<FeatureclassName\>/\<QueryName\>.cpg*

The default output folder to which the exported shapefiles are to be
written is taken from the *\\Warehouses* folder specified on the **File
Locations** tab (**Tools \> Option**s); however, you can specify another
output folder. The feature classes of that connection or queries are
exported to the specified output folder. The command does not allow
exporting from multiple connections in a single export operation.

A GeoMedia warehouse configuration file (*.ini*) is also written in the
output folder with the "TEXT ENCODING", "SERVE NUMERIC WIDTH AS
INTEGER", "SERVE NUMERIC WIDTH AS LONG", and "SERVE NUMERIC WIDTH AS
SINGLE" keywords per the export settings. The "SERVE NUMERIC WIDTH AS
INTEGER", "SERVE NUMERIC WIDTH AS LONG", and "SERVE NUMERIC WIDTH AS
SINGLE" keywords are included based on the presence of registry DWORD
values "AVExportIntegerWidth", "AVExportLongWidth", and
"AVExportSingleWidth" under the registry key
*HKEY_LOCAL_MACHINE\\SOFTWARE\\WOW6432Node\\Intergraph\\Applications\\*,
respectively. The name of the warehouse configuration file is the same
as the output folder name. When export is performed to a root folder,
the name of exported file is *Export.ini*.

You also have the option to export 3-D coordinate information or not;
the default is to export 2-D coordinate information. Additionally, you
can specify whether GeoMedia coded PickList values need to be exported
as descriptions if PickList fields are present in the selected features.
The default is to export the values associated to PickList field enabled
fields.

For each export operation, this command generates a log file
(*Export.log*) in the output folder. If this file already exists, the
log information is appended.

**Export to Shapefile** supports exporting the geometry types Point,
Line, Area and Compound. The geometry type is based on the primary
geometry field. Graphic feature records with null geometry are exported.
For compound feature class, the command exports only the geometries of
the geometry type you select: point, line, area (the default), or all.
If you specify that the compound features are to be exported to all
three shape file types, three shape files are created in the output
folder, one each for point, line, and area geometry types. The names of
the output files are suffixed by the geometry type names. Arcs and
composite polylines are converted to stroked polylines, and composite
polygons are converted to polygons. This command also lets you export
the rotation angle when you are exporting a feature class with oriented
point geometry. Text feature classes cannot be exported because the
shapefile format does not support them.

You can create a new shapefile or append to an existing one. When
appending to an existing shapefile, the feature-class definition of the
features being exported and the shapefile to which you are exporting
data must be identical because a shapefile can contain only a single
feature class. By default, this command appends to any existing
shapefile(s) present in the output subfolder. If any error is found
during appending, it is reported in the log file.

When exporting a feature class with Oriented Point geometries, the
orientation information is preserved by adding a numeric field to the
output shapefile definition. This extra field is not added only when
DWORD value AVExportPreserveRotation under the registry key
"HKEY_LOCAL_MACHINE\\SOFTWARE\\WOW6432Node\\Intergraph\\Applications\\"
is present and is set to 0. This additional field, named GMRotation, can
then be associated to the exported point geometry in the output
shapefile through an ArcView .*avl* file. This field contains the angle
value representing the orientation of the point in decimal degrees
relative to horizontal. Positive angles represent a counterclockwise
rotation from horizontal, and negative angles represent a clockwise
rotation from horizontal. The valid range of the angle values is --360
to +360.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Shapefile format does not support
attribute field names longer than 10 characters. When exporting to
shapefile, GeoMedia has logic that will automatically shorten the field
name to conform to the 10-character limit imposed by the shapefile
format.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Shapefile text fields may only be
254 characters in length. When exporting to shapefile, GeoMedia will
automatically shorten text field values that are 255 characters in
length to avoid data corruption.

To export data to shapefile format:

1.  Connect to the existing warehouse from which you want to export
    data.

2.  *Optional:* Use the **Home \> Properties and Information \>
    Coordinate System** command to review or change the coordinate
    system to be used for the exported shape files.

3.  Select **Manage Data \> Outputs and Exports \> Export to \>
    Shapefile**.

4.  Select the appropriate items from the **Features to export**
    treeview.

    The default path of the file to contain the exported data is taken
    from the \\Warehouses folder and displayed in the **Export folder**
    field.

5.  *Optional:* Change the default path of the warehouse folder in the
    **Export folder** field.

6.  Select the appropriate **Output geometry type for the highlighted
    features** option(s).

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} These options are
    enabled only when a compound geometry treeview entry is highlighted.
    For feature classes/queries of the compound geometry type, all the
    options in the frame are enabled (with **Area** as the default).

7.  Check the appropriate **Export options** check box(es).

8.  Select the appropriate format from the **Text encoding** drop-down
    list.

9.  Click **Apply** to begin exporting.

    If the **Append to existing shapefile(s)** check box is **not**
    checked, and if the shapefile for at least one feature class already
    exists in the export folder, a confirmation message is displayed
    stating that at least one output shapefile is overwritten, asking if
    you want to continue. If you do, the existing shape file is
    overwritten; otherwise, the export process does not take place.

    If the **Append to existing shapefile(s)** check box **is** checked,
    and if the shapefile for at least one feature class already exists
    in the export folder, a confirmation message is displayed stating
    that at least one output shapefile is appended, asking if you want
    to continue. If you do, the existing shape files is appended (only
    when the feature class definition of the input feature class record
    set must match that of the existing output shapefile); otherwise,
    the export process does not take place.

    If the **Export picklist values as descriptions** check box is
    checked, the command removes the coded picklist value fields and
    replaces them with the corresponding description fields.

    If the **Export point geometry type as multipoint shape** check box
    is checked, the command exports point features as
    Multipoint/MultipointZ shape type. Otherwise, point features are
    exported as Point/PointZ shape type.

10. Continue the export process until complete; then click **Close** to
    dismiss the **Export to Shapefile** dialog box.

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
