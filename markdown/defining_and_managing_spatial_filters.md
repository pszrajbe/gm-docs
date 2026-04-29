### Defining and Managing Spatial Filters {#t131442 .heading3}

To limit the geographical area and thus the number of features that can
appear in the map window, you can define a spatial filter in the
GeoWorkspace and apply it to data in the GeoWorkspace with the **Spatial
Filter** command.  Depending on the size of your data set, spatial
filters can save a great deal of processing time.  This command performs
GeoWorkspace-level spatial filtering by setting the spatial filter and
operator on all features and queries, including Geocode queries in the
GeoWorkspace.  There can be only one active spatial filter definition at
a time for the entire GeoWorkspace, so setting or changing the spatial
filter simply sets the geographic scope of all operations in the
GeoWorkspace.  

You can define the filter geometry by the following methods:

- By placing a fence, which can be rectangular, polygonal, or circular.
- By selecting a reference feature by name from a feature class of area,
  or compound or image geometry type.
- By having area, compound, or image features in a select set.
- By using the active map window extent as filter geometry.  
- By applying an existing spatial filter definition.

When you define a filter through any of these methods (except by
applying an existing spatial feature definition), the software
automatically assigns a default name, which is displayed on the
**Spatial Filter** dockable control, based on the definition method.
 You can later rename the filter through the **Named Spatial Filters**
option.

The default spatial filter names are as follows:

  --------------------------- ---------------------------------------
  Filter Type                 Default Filter Name
  Named Spatial Filters       \<actual name of the spatial filter\>
  Select Reference Features   **Selected Reference Feature Filter**
  Select Set                  **Select Set Filter**
  Active Map Window Extent    **Map Window Extent Filter**
  Rectangular Fence           **Rectangular Fence Filter**
  Polygonal Fence             **Polygonal Fence Filter**
  Circular Fence              **Circular Fence Filter**
  Remove Filter               **No Active Filter**
  --------------------------- ---------------------------------------

After you have defined spatial filters, you can manage these filters by
using the following commands accessed from the **Spatial Filter**
dockable control: **Spatial Filter Options**, **Named Spatial Filters**,
**Fit Spatial Filter**, and **Remove Filter**.

See the following example workflows for **Spatial Filter**:

- [To Define a Spatial Filter by Select Reference
  Features](353499.htm "To Define a Spatial Filter by Select Reference Features"){#h131443
  .jumptemplate target="_self"}
- [To Define a Spatial Filter by Select
  Set](353506.htm "To Define a Spatial Filter by Select Set"){#h353548
  .jumptemplate target="_self"}
- [To Define a Spatial Filter by Active Map Window
  Extent](353518.htm "To Define a Spatial Filter by Active Map Window Extent"){#h353531
  .jumptemplate target="_self"}
- [To Define a Spatial Filter by
  Fence](353520.htm "To Define a Spatial Filter by Fence"){#h353532
  .jumptemplate target="_self"}
- [To Select/Modify Spatial Filter
  Options](353522.htm "To Select/Modify Spatial Filter Options"){#h353533
  .jumptemplate target="_self"}
- [To Manage Spatial
  Filters](353524.htm "To Manage Spatial Filters"){#h353534
  .jumptemplate target="_self"}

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
|                                                                              |
| [Outputting Feature Data to                                                  |
| Warehouses](outputting_feature_data_to_warehouses.htm){target="_self"}       |
+------------------------------------------------------------------------------+
