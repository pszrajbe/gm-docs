### Outputting to GeoTIFF in GeoMedia Professional {#t131513 .heading3}

Use **Raster \> Utilities \> Output to GeoTIFF** (GeoMedia Professional)
to write a selected TIFF image as a new GeoTIFF image file containing
geographic header information (also called GeoTIFF tags).

Before using this command, the selected TIFF image is assumed to display
in the correct location. The image could have been inserted into the
warehouse with **[Insert Interactive
Image](inserting_an_image_interactively.htm "Inserting an Image Interactively in GeoMedia Professional"){#h131514
.jumptemplate target="_self"}** and registered with **[Image
Registration](registering_an_image.htm "Registering an Image in GeoMedia Professional"){#h131518
.jumptemplate target="_self"}**, or it could have been placed using the
**[Insert Georeferenced
Images](inserting_georeferenced_images.htm "Inserting Georeferenced Images"){#h131524
.jumptemplate target="_self"}** command. The output header information
(also called GeoTIFF tags) in the GeoTIFF file allows the image to be
inserted into another GeoWorkspace in the correct geographic location
using **Insert Georeferenced Images**, or it can be used in other
software packages that accept GeoTIFF-formatted image files.

You can only select one image at a time.  Output to GeoTIFF makes a copy
of the originally selected file to the folder and filename specified.
 The original file is not modified in any way.  Then, the command writes
new GeoTIFF tags (overwriting any existing ones) to the header of the
new image file. The command takes the coordinate system of the
GeoWorkspace and the associated raster matrix as input to write these
GeoTIFF tags.

By default, a companion world file is also created for the GeoTIFF file
being output. The world file has the same name as the new file, except
with a *.tfw* extension. Thus, if an application does not support
GeoTIFF placement, it can use the world file. A world file is simply the
six necessary components of an Affine matrix that define the mapping
from pixel to world coordinates. Unlike the GeoTIFF tags, the world file
does not include any coordinate system information.

**Output to GeoTIFF** can write out to only certain projections and
datums of coordinate systems. **Insert Georeferenced Images** can,
however, read almost any data that is correctly defined within the
GeoTIFF specifications. You can use the GeoMedia Desktop tiers to insert
any GeoTIFF image with **Insert Georeferenced Images**. You can use
GeoMedia Professional to output some TIFF images as GeoTIFF images as
long as the coordinate system is one of those supported by Output to
GeoTIFF.

1.  Select a registered TIFF image that was inserted using either the
    **Insert Interactive Image** or **Insert Georeferenced Images**
    commands.  If the image is placed using the **Insert Georeferenced
    Images** command, go to Step 3.

2.  Register the image with **[Image
    Registration](registering_an_image.htm "Registering an Image in GeoMedia Professional"){#h131518_2
    .jumptemplate target="_self"}** to the correct geographic location.

    OR

    Move the image to the correct location.

3.  Select the image.

4.  Select **Raster \> Utilities \> Output to GeoTIFF**.

5.  On the
    **[Save](save_as_common_dialog_box.htm "Save As (Common) Dialog Box"){#h130906
    .jumptemplate target="_self"}** dialog box, select the appropriate
    folder to which to save the file.

6.  Type the appropriate filename; then click **OK**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Your original data is protected because you cannot overwrite the
  original TIFF file with **Output to GeoTIFF**. If you should happen to
  enter an output name that is the same as the original TIFF file name,
  the software notifies you that the existing file will be overwritten,
  but when you click **OK** on the **Save** dialog box, the software
  then alerts you that you cannot overwrite the original file.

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
| [Outputting Feature Data to                                                  |
| Warehouses](outputting_feature_data_to_warehouses.htm){target="_self"}       |
+------------------------------------------------------------------------------+
