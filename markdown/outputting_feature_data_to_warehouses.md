### Outputting Feature Data to Warehouses {#t131494 .heading3}

You can output feature data in any supported format to a warehouse with
the **Output to Feature Classes** command.  You must have at least one
read-write open connection to use this command.

**Output to Feature Classes** lets you perform the following:

- Output single and multiple sets of features
- Output selected fields from each set of features
- Control output, key, and autonumber modes
- Review the coordinate system of the primary geometry of the source
  features and target feature classes
- Set the user-defined coordinate system for the geometry of the new
  target feature classes

This command creates feature classes from the chosen sets of features,
replicating the schema of the source data in the output connection and
transferring all metadata to the feature class and each of its fields.
 The output features are static and are stored in the database; in
contrast, queries are dynamic and are not stored in a database.

Picklist definitions for the source fields are transferred along with
all other GeoMedia metadata about a field. If a picklist definition
references a table that is another feature class, then you are required
to select that referenced feature class for output. The definition of
the picklist is transferred to the output connection but until the
referenced feature class is also output, the picklist is not functional.
However if a picklist definition references a table that is
[not]{.underline} a feature class, then that table is automatically
copied, along with the picklist definition, during the output of the
feature class.

The picklist table name and field names may be adjusted according to the
target connection type, for example by conversion to uppercase (for
Oracle) or to lowercase (for PostGIS), or by the prefixing of a schema
name (for both Oracle and PostGIS if the default schema is not
'public'). If the table name and field names are renamed for an input
source feature class that is a part of a picklist definition, or if the
source feature class that is a part of the picklist definitions is not
output, the picklist definition in the target connection may be orphaned
or incorrectly defined. In such cases, the log file GMOTTS.log contains
information or warning messages related to picklist definition handling.
GeoMedia tools (e.g. Feature Class Definition command or Database
Utilities) and/or other database administration tools can be used to
correct the picklist definitions in the target connection.

**Output to Feature Classes** also allows you to output a feature class
from a connection back into itself provided the target table name does
not conflict with existing table names.  However, the command does not
allow appending, force appending, updating, or append-and-update
operations back into the same feature class.

1.  Select **Manage Data \> Outputs and Exports \> Output to Feature
    Classes** to open the **[Output to Feature
    Classes](output_to_feature_classes_dialog_box.htm "Output to Feature Classes Dialog Box"){#h131495
    .jumptemplate target="_self"}** dialog.
2.  On the **General** tab, select the appropriate items from the
    **Source features to output** treeview.
3.  Select the appropriate target connection from the **Target
    connection** drop-down list.
4.  Select the **Advanced** tab; then for a selected source feature,
    select the appropriate name from the corresponding **Target Feature
    Class** cell list, edit an existing name, or type a new name.
5.  If necessary, change the **Output Mode**, **Key Mode**, and
    **AutoNumber Mode** values.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can select these modes from
the right-click menu after you select a column cell.  You can also set a
mode to all rows in bulk.

1.  *Optional:*  Click **Select Source Attributes** to select a subset
    of fields if only one record is selected in the grid.

2.  *Optional:*  Click **Target Coordinate System** to review, define,
    or assign a coordinate system.  Continue with Steps 8 through 9.

3.  Select the appropriate name from the **Coordinate systems** list.

4.  Click **New** to define a new coordinate system on the **Define
    Coordinate System File Properties** dialog.

    OR

    Click **Review** to review the selected coordinate system.

    OR

    Click **Assign** to assign the selected coordinate system to the
    selected target feature class(es) being output in **New** mode.

5.  *Optional:*  Select **Display target feature classes in map window**
    to add a new legend entry to the active map window for each selected
    feature class.

6.  Click **OK**.

    The dialog closes and a confirmation message shows the following
    information:

    **The output process will result in:**

    **\<n\> feature classes -- New mode**

    **\<n\> feature classes -- Append mode**

    **\<n\> feature classes -- Force Append mode**

    **\<n\> feature classes -- Update mode**

    **\<n\> feature classes -- Append and Update mode**

    **Do you want to continue?**

7.  Click **Yes** to output the data from the source features to the
    target warehouse.

    The status information and progress during processing display in the
    status bar, and the log file GMOTTS.log is created.  Optionally, new
    legend entries are added to the active map window.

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
+------------------------------------------------------------------------------+
