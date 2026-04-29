### Geometry Tab {#t121363 .heading3}

The **Geometry** tab is enabled when the selected feature class contains
a geometry field.  This tab contains a grid with three columns: **Field
Name**, **Geometry Type,** and **Description**.

![GeometryTab](0121364.png){#f660502
.hgdalloutputslinkedgeomediatemplate height="392" width="511" vspace="0"
hspace="0" align="bottom" border="0"}

For SQL Server Spatial two additional columns are presented, **Native
Geometry** and **Native SRID**. Both of these columns must be set up
correctly in order to meet the SQL Server Spatial metadata requirements.

![FeatureClassPropertiesSQLServerSpatial](0660502%281%29.png){#f660843
.hgdalloutputslinkedgeomediatemplate height="392" width="625" vspace="0"
hspace="0" align="bottom" border="0"}

For SQL Server Spatial, PostGIS and GeoPackage an additional column is
presented, GDO Geometry. This column must be set up correctly in order
to meet the metadata requirements. For Geometry Type of SpatialLine or
SpatialArea, no GDO Geometry column is used and cannot be selected; For
other Geometry Type values, the GDO Geometry column will be populated
with a list of available GDO geometry field names. Selection of a GDO
geometry field name is optional when Geometry Type is SpatialPoint or
SpatialAny, but is required when Geometry Type is SpatialCoverage or
GraphicText.

![GM_DbUtil_GeomTab_PostGIS_New](921279.png){#f921279
.embeddedpngfiletemplate height="391" width="507" vspace="0" hspace="0"
align="bottom" border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Field Name**

Lists the geometry field name present in the selected feature class. For
GeoPackage and PostGIS, this field is populated with native geometries
available for the feature class being edited.

**Geometry Type**

For Access databases, the Geometry Type column will default to the
geometry set when the table was created. You can change the geometry
type here, but be careful to set the geometry to the correct type for
the data stored.

For Oracle Object Model databases, **Database Utilities** will look at
the Oracle GTYPE for the existing geometry objects to determine the
default geometry type. If the tables are empty or the GTYPE cannot be
determined, the geometry type will be set to SpatialAny. In either case,
you can always override this by selecting the type of geometry you want
to use from the available drop-down list.

For SQL Server Spatial, the Geometry Type column will be determined by
the geometry types of the top 1000 available geometry instances in the
native geometry field. If there is more than one geometry type category
returned (for example, Point and MultiPoint are of the same category;
Polygon, MultiPolygon and CurvePolygon are also of the same category),
the geometry type will be set to SpatialAny. You can override the
geometry type to the correct geometry to use, if incorrect.

For PostGIS, the Geometry Type column will be determined based on the
geometry column type in the database.

For SQL Server Spatial, there is a requirement for the existence of the
fields **GDO Geometry** and **Native SRID**. Set the geometry type to
the correct geometry to use, set the appropriate GDO geometry, and set
the appropriate Spatial Reference ID.

Regardless of the connection, the **Geometry Type** drop-down list
includes both the spatial and graphic geometry types. Generally, you
would never use the graphic types, with the exception of GraphicText,
for text-based feature classes.

**Native SRID**

Available for SQL Server Spatial only, the contents of this field are
taken from the underlying SQL Server database spatial_reference_systems
view. Depending on the native spatial type (geometry or geography),
users must choose:

- Projected (SRID 0) for geometry types
- Any other unprojected for geography types

For SQL Server Spatial, PostGIS and GeoPackage, there is a requirement
for the existence of the fields - GDO Geometry. Set the geometry type to
the correct geometry to use, set the appropriate GDO geometry.

Regardless of the connection, the Geometry Type drop-down list includes
both the spatial and graphic geometry types. Generally, you would never
use the graphic types, with the exception of GraphicText, for text-based
feature classes.

**GDO Geometry**

- Available for SQL Server Spatial, PostGIS and GeoPackage, this field
  is populated with GDO geometries available for the feature class being
  edited.

**Description**

This field contains the description defined on the selected geometry
field. You can enter a new description or change the existing one.

**Primary Geometry Field**

Lists all the geometry fields on the selected feature class. The
selected entry will be the primary geometry field for the feature class.
The primary geometry field is the only geometry that can be edited in
GeoMedia. The other geometry fields will be displayed but will not be
editable. By default, the first entry in the list is selected as the
primary geometry field.

+-------------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                                  |
|                                                                                           |
| [Overview of the Database Utilities](database_utilities.htm){target="_self"}              |
|                                                                                           |
| [Using Database Utilities with                                                            |
| Access](using_database_utilities_with_access.htm){target="_self"}                         |
|                                                                                           |
| [Using Database Utilities with the Oracle Object                                          |
| Model](using_database_utilities_with_the_oracle_spatial_object_model.htm){target="_self"} |
|                                                                                           |
| [Using Database Utilities with SQL Server (including SQL                                  |
| Azure)](using_database_utilities_with_sql_server_azure.htm){target="_self"}               |
|                                                                                           |
| [Using Database Utilities with SQL Server Spatial (including SQL                          |
| Azure)](using_database_utilities_with_sql_server_no_azure.htm){target="_self"}            |
|                                                                                           |
| [Using Database Utilities with PostGIS](750010.htm){target="_self"}                       |
|                                                                                           |
| [Using Database Utilities with GeoPackage](892869.htm){target="_self"}                    |
|                                                                                           |
| [Database Connection Dialog Box](database_connection_dialog_box.htm){target="_self"}      |
|                                                                                           |
| [Database Utilities Dialog Box](database_utilities_dialog_box.htm){target="_self"}        |
|                                                                                           |
| [Create GDOSYS Schema (Metadata Tables) Dialog                                            |
| Box](create_gdosys_schema_metadata_tables_dialog_box.htm){target="_self"}                 |
|                                                                                           |
| [Insert Feature Class Metadata Dialog                                                     |
| Box](insert_feature_class_metadata_dialog_box.htm){target="_self"}                        |
|                                                                                           |
| [Edit Feature Class Metadata](edit_feature_class_metadata.htm){target="_self"}            |
|                                                                                           |
| [Feature Class Properties Dialog                                                          |
| Box](feature_class_properties_dialog_box.htm){target="_self"}                             |
|                                                                                           |
| [General Tab](general_tab.htm){target="_self"}                                            |
|                                                                                           |
| [Attributes Tab](attributes_tab.htm){target="_self"}                                      |
|                                                                                           |
| [Select Sequence Dialog Box](select_sequence_dialog_box.htm){target="_self"}              |
|                                                                                           |
| [New Sequence Dialog Box](new_sequence_dialog_box.htm){target="_self"}                    |
|                                                                                           |
| [Delete Feature Class Metadata Dialog                                                     |
| Box](delete_feature_class_metadata_dialog_box.htm){target="_self"}                        |
|                                                                                           |
| [Assign Coordinate System Dialog                                                          |
| Box](assign_coordinate_system_dialog_box.htm){target="_self"}                             |
|                                                                                           |
| [Select Coordinate System Dialog                                                          |
| Box](select_coordinate_system_dialog_box.htm){target="_self"}                             |
|                                                                                           |
| [Rename Coordinate System Dialog                                                          |
| Box](edit_coordinate_system_dialog_box.htm){target="_self"}                               |
|                                                                                           |
| [Create Modification Log Triggers Dialog                                                  |
| Box](create_modification_log_triggers_dialog_box.htm){target="_self"}                     |
|                                                                                           |
| [Supporting Topics](121397.htm){target="_self"}                                           |
|                                                                                           |
| [About Hexagon](573725_2.htm){target="_self"}                                             |
+-------------------------------------------------------------------------------------------+
