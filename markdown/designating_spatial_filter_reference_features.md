### Designating Spatial Filter Reference Features {#t131460 .heading3}

**Spatial Filter Reference Features** let you designate feature classes
that will not be subject to spatial filtering.  These spatial filter
reference features provide you with a visual reference system for
defining spatial filters.  You can select a set of individual feature
classes from any number of warehouse connections, rather than a single,
entire connection.  

When a feature class is designated as containing spatial filter
reference features, it plays that role in addition to its routine role
as a spatially filtered feature class.  It is available in both filtered
and unfiltered form.  You can thus select the unfiltered form from the
**Reference Feature** node for use with other commands, for example,
**Add Legend Entries** and **Attribute Query**.

To designate spatial reference features, you first select a connection
to display the corresponding feature classes from which you select those
you want to designate.  You cannot designate nongraphic feature classes
or queries as spatial filter reference features.  Spatial filtering is
inherently performed through data servers, while queries inherit spatial
filtering through the filtering of their input data.  However, you can
create queries from reference features, which yields essentially the
same effect. When performing an Attribute Query against a spatial filter
reference feature using the LIKE keyword to perform a wildcard search,
you must use the wildcard characters \"%\" (percent) and \"\_\"
(underscore) rather than the wildcard characters native to the
underlying database being queried (if different).

It is easy to identify all feature classes within a connection as being
spatial filter reference features.  However, any feature classes
subsequently added to the connection are not automatically considered to
be reference features.  In other words, it is the feature classes within
the connection, not the connection itself, which are so designated.

After designating your reference features, you would typically define a
corresponding spatial filter using the **Select Reference Features**
command, as in the following example workflow:

1.  Select **Manage Data \> Warehouses \> Spatial Filter \> Spatial
    Filter Reference Features** (GeoMedia Desktop) or **Manage Data \>
    Warehouses \> Reference Features** (GeoMedia Viewer).

2.  Select the appropriate connection from the **Spatial Filter
    Reference Features** dialog.

3.  Check the appropriate **Feature classes** check boxes; then click
    **OK**.

    All the selected feature classes are set as reference features.  Any
    unselected feature classes that were previously reference features
    are reset as non-reference features.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If a connection
    node is checked/unchecked, all the feature classes available in the
    connection are checked/unchecked.

4.  Click **Select Reference Features** on the **[Spatial
    Filter](spatial_filter_dockable_control.htm "Spatial Filter Dockable Control"){#h131444
    .jumptemplate target="_self"}** dockable control.

5.  Select the appropriate reference feature class from the **Select
    features** from drop-down list on the **[Select Reference
    Features](select_reference_features_dialog_box.htm "Select Reference Features Dialog Box"){#h131452
    .jumptemplate target="_self"}** dialog.

6.  Select the appropriate attribute from the **Feature name attribute**
    drop-down list; then click **Show Values**.

7.  Select the appropriate feature(s) from the **Features to use as
    spatial filter** list; then click **OK** to perform the filtering.

+------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                               |
|                                                                        |
| [Warehouses](131438.htm){target="_self"}                               |
|                                                                        |
| [Creating a Warehouse](creating_a_warehouse.htm){target="_self"}       |
|                                                                        |
| [Connecting to a                                                       |
| Warehouse](connecting_to_a_warehouse.htm){target="_self"}              |
|                                                                        |
| [Editing a Warehouse                                                   |
| Connection](editing_a_warehouse_connection.htm){target="_self"}        |
|                                                                        |
| [Defining and Managing Spatial                                         |
| Filters](defining_and_managing_spatial_filters.htm){target="_self"}    |
|                                                                        |
| [Managing Warehouse                                                    |
| Images](managing_warehouse_images.htm){target="_self"}                 |
|                                                                        |
| [Exporting Data to                                                     |
| AutoCAD](exporting_data_to_autocad.htm){target="_self"}                |
|                                                                        |
| [Exporting Data to Design                                              |
| Files](exporting_data_to_design_files.htm){target="_self"}             |
|                                                                        |
| [Exporting Data to File Geodatabase](658838.htm){target="_self"}       |
|                                                                        |
| [Exporting to GML](exporting_to_gml.htm){target="_self"}               |
|                                                                        |
| [Exporting Data to MapInfo Interchange                                 |
| Format](exporting_data_to_mapinfo_interc.htm){target="_self"}          |
|                                                                        |
| [Exporting to an Oracle Object Model Database in GeoMedia Professional |
| and GeoMedia                                                           |
| Advantage](exporting_to_an_oracle_object_mo.htm){target="_self"}       |
|                                                                        |
| [Exporting Data to                                                     |
| Shapefiles](exporting_data_to_shapefiles.htm){target="_self"}          |
|                                                                        |
| [Exporting to an SQL Server Database in GeoMedia Professional and      |
| GeoMedia                                                               |
| Advantage](exporting_to_an_ms_sql_server_da.htm){target="_self"}       |
|                                                                        |
| [Feature Caching - Explained](460217.htm){target="_self"}              |
|                                                                        |
| [Feature Caching - Process](660834.htm){target="_self"}                |
|                                                                        |
| [Feature Caching - Batch Publishing](661261.htm){target="_self"}       |
|                                                                        |
| [Outputting to GeoTIFF in GeoMedia                                     |
| Professional](outputting_to_geotiff.htm){target="_self"}               |
|                                                                        |
| [Outputting Feature Data to                                            |
| Warehouses](outputting_feature_data_to_warehouses.htm){target="_self"} |
+------------------------------------------------------------------------+
