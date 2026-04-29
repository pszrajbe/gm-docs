### Exporting Data to AutoCAD {#t131466 .heading3}

Use **Manage Data \> Outputs and Exports \> Export to \> AutoCAD** to
export spatial data from any read-write or read-only warehouse
connection into any of the AutoCAD Release Versions R14, 2000, 2004,
2007, 2010, 2013, and 2018 *.dwg* or binary *.dxf* format or into ASCII
*.dxf* format.  This command writes the selected feature to a new output
file in the folder you specify, overwrites the data in an existing file,
or appends the data to an existing *.dwg* or *.dxf* file.

**Export to AutoCAD** lets you export in the following two ways:

- **Export attributes**---Exports attribute information in the input
  feature as extended data to the corresponding entity in the output
  *.dxf* or **.***dwg* file or, as block attributes and all the
  geometries (of any type) as BLOCKs in the output *.dxf* or *.dwg*
  file, or as linkage details.  In the linkage details option, only the
  linkage information is exported to the output drawing file, and not
  the actual attribute data.  The default option is not to export the
  attribute information for each graphic object.
- **Export 3-D coordinates**---Exports 3-D or 2-D features; the default
  is 2-D (unchecked).

If you are exporting a point feature or a compound feature as block
references, you have the option to specify the following:

- Block AutoCAD drawing filename (*.dwg* or *.dxf*).
- Block name from all the block names available in the specified block
  drawing file and the output file (in append mode).
- Block scale factor, which can be any positive value.  This scaling
  value along with the orientation of the point geometry is applied on
  the specified block while exporting the point features.  The default
  value is 1.0.

In the export process, the input features are transformed to the
GeoWorkspace coordinate system.  Also, an accompanying *.csf* file is
generated in the same folder as the output file that represents the
coordinate system used during the transformation.  The name of the
generated *.csf* file is the same as the name of the output file, but
with a *.csf* extension.

1.  Connect to an existing warehouse from which data is to be exported.

2.  Select **Manage Data \> Outputs and Exports \> Export to \>
    AutoCAD**.

3.  Specify the feature to export in the **Features to export** field on
    the **[Export to
    AutoCAD](export_to_autocad_dialog_box.htm "Export to AutoCAD Dialog Box"){#h131467
    .jumptemplate target="_self"}** dialog box.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}The dialog box items
    enabled or disabled vary depending on whether you select for export
    a linear or an area feature or select a compound or text feature.

4.  In the **Output file name** field, if an output file name other than
    the default is required, select or type the name of a file to
    contain the exported data.

5.  Select the appropriate **Output file mode** option.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The **Output file
    mode** options are enabled only if the output file name is an
    existing file.

6.  Select the appropriate **Output file type** option.

7.  Select the **Output file version** from the drop-down list if an
    output file version other than the default AutoCAD 2018 is required.

8.  *Optional:*  Check the **Export attributes** check box; then select
    the appropriate attribute option.

    If you select **As database linkages**, click **Linkage Details**;
    then set the appropriate values on the **[Linkage
    Details](linkage_details_dialog_box.htm "Linkage Details Dialog Box"){#h131470
    .jumptemplate target="_self"}** dialog box.

9.  In the **Layer name** drop-down list, if a layer name other than the
    default (selected feature name) is required, select or type the name
    of a layer to contain the exported data.

    If you select **By attribute** from the **Layer name** drop-down
    list, select the appropriate existing attribute from the **Attribute
    name** drop-down list.

10. Set the appropriate layer visibility options.

11. If a line type other than the default CONTINUOUS is required, select
    or type an AutoCAD line type file name (*.lin*) in the **Line type
    file name** field.

12. Select the **Line type name** from the drop-down list.

13. If you are exporting text features, if a text style other than the
    default **STANDARD** is required, select or type an AutoCAD text
    style name in the **Text style name** field.

14. Specify the text properties as appropriate.

15. *Optional for point or compound feature:* Check the **Export point
    as block reference** check box; then type or select the appropriate
    **Block drawing file name**.

16. Select the **Block name**; then type the **Block scale**.

17. *Optional:*  Check the **Export options / 3-D coordinates** check
    box.

18. Click **Apply** to export the data.

19. Continue the export process until complete; then click **Close** to
    dismiss the **Export to AutoCAD** dialog box.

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
