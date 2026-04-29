### Exporting to an Oracle Object Model Database in GeoMedia Professional and GeoMedia Advantage {#t131492 .heading3}

**Export to Oracle Object Model** (GeoMedia Professional and GeoMedia
Advantage) allows you to export data from any GeoMedia-supported data
warehouse to an Oracle Object Model database for use with the GeoMedia
product suite. This command is intended for use as a data migration tool
for loading large amounts of data into a database by generating ASCII
files that can be used by Oracle\'s **SQL \*Loader.**  It will either
create new records or append to existing records.  It is not intended to
be used as an update tool; you should use the **[Output to Feature
Classes](outputting_feature_data_to_warehouses.htm "Outputting Feature Data to Warehouses"){#h131493
.jumptemplate target="_self"}** command to update existing records.\
 \
Exporting to an Oracle Object Model database creates the following files
for each feature exported: *\<Full path of feature in
treeview\>\_\<FeatureName\>\_pre.sql, \<Full path of feature in
treeview\>\_\<FeatureName\>.ctl*, *\<Full path of feature in
treeview\>\_\<FeatureName\>.dat*, *\<Full path of feature in
treeview\>\_\<FeatureName\>\_post.sql*, and *Import.bat*. Only one
*Import.bat* file is created for a given export run. An *export.log*
file is also generated noting either the cause of the failures if error
conditions arise or the number of features successfully exported per
feature class during the export process.  Error conditions are not
reported while **Export to Oracle Object Model** is running. The purpose
of this is to improve performance and to ensure uninterrupted exports of
large sets of data.  Review the *export.log* file to determine if any
errors occurred during the export process.

The **Export 3D coordinates** option lets you choose whether or not to
export 3-D coordinate information.  If you do not choose this option,
only 2-D coordinates are written to the database, and the height
information is discarded.  This is beneficial for both performance
reasons and if your data contains arcs since Oracle does not support
circular arcs in 3-D. Once data has been loaded to the feature class,
you cannot change its dimensions without recreating the table\'s
geometry field. If you plan to eventually use all three dimensions, you
should choose to output the z values here By default, 3-D coordinates
will be written.

The export process uses the coordinate system of the GeoWorkspace and
not that of the original data.  Make sure the GeoWorkspace is set to the
correct coordinate system before the export process is run.

The export process detects picklist definitions for fields in the data
being exported, and generates additional Oracle SQL Loader files to
export the picklist definitions and values.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Only features containing geometry recognizable as native Oracle Object
  geometry types can be exported. Images cannot be exported with this
  command.
- If the export process is run using a folder containing files from a
  previous export; both the *Import.bat* file and the *export.log* file
  will be overwritten.  Make sure this is your intent before proceeding.
- **Export to Oracle Object Model** allows you to export only 2-D
  coordinate information if required.  This will reduce the amount of
  data actually stored in the database.  By default, the software uses
  3-D.
- Non-graphic features will be exported as well as features containing
  no data.
- Spatial filters will effect what data is exported.

To Export Data to Oracle Object Model

1.  Connect to the existing warehouse from which you want to export
    data.
2.  Select **Manage Data \> Outputs and Exports \> Export to \> Oracle
    Object Model**.
3.  Select the appropriate items from the **features to export**
    treeview on the **[Export to Oracle
    Object](export_to_oracle_object_dialog_b.htm "Export to Oracle Object Model Dialog Box"){#h131503
    .jumptemplate target="_self"}** dialog box.
4.  *Optional:*  Check the **Export 3D coordinates** check box.
5.  Select the appropriate export folder.
6.  Click **Apply** to export the data.
7.  Examine the output ASCII files, and modify them if necessary.
8.  Run the output script file (*Import.bat*) on the Oracle server, or
    on a system where an administrative client has been installed (the
    administrative client includes **SQL \*Loader**).  
9.  Use the Oracle Administrator tools to create a spatial index on the
    tables.

###  {#section .heading3}

To Import Data to New Warehouse After Export

1.  Create a user account in Oracle that will contain the data.

2.  Ensure that the GDOSYS schema already exists in the Oracle instance.

3.  Open a **Command Prompt** in the containing the output files from
    the **Export to Oracle Object Model** process.

4.  Run the following in the **Command Prompt** window:

    import \<user\>/\<pswd\>@\<server\>

    where directory

    \<user\> /\<pswd\> is your Oracle username and password (not
    GDOSYS).

    \<server\> is your SQLNET connection name.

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
