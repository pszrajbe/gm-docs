### Managing Warehouse Images {#t131461 .heading3}

The **Images** command lets you manage the image records that exist in
an image feature class of a selected warehouse connection.  These image
records are shown on the dialog box as either a filename or an XML
(Extensible Markup Language) moniker.  You can display, update, delete,
and validate image records with a filename in a read-write connection;
in a read-only connection, you can only display and validate the
records.  For those image records with an XML moniker, you can only
display or delete the records in a read-write connection and only
display those in a read-only connection.

Each image record listed for a connection has a corresponding icon to
denote the status of the image:  valid, invalid, or unknown.  An XML
moniker is always considered valid, so the associated icon is always the
valid icon.

This command displays selected images from an image feature class in an
open warehouse connection in the active map window.  You can choose one
or more valid image entries (which can be filenames, XML monikers, or
both) and display these images using a single legend entry or separate
legend entries for each selected image.  Alternatively, you can create a
query from selected images to be added to the legend at a later time.

The **Images** command also lets you review the image entries and update
the paths to any filename image entries, single or multiple, not
pointing to valid images files.  You cannot, however, update multiple
image entries that contain both filenames and XML monikers, nor single
or multiple XML monikers, which are always considered valid.  The path
to the image is stored in the image feature class rather than the
warehouse.  If the location of the image file is changed, you can update
the path stored in the geometry column with the **Images** command.  The
image files of the selected filename entries are automatically validated
and their associated icons are updated after the update operation.

If an image will no longer be used, you can delete its record from its
image feature class with the **Images** command.  (You can also select
the image in the map window and use the **Delete Feature** command, or
you can delete the feature class entirely with the **Feature Class
Definition** command.)

To Display Selected Warehouse Images in a Map Window

1.  Select **Manage Data \> Feature Data \> Images** to open the
    **[Images](images_dialog_box.htm "Images Dialog Box"){#h131462
    .jumptemplate target="_self"}** dialog box.
2.  Select an appropriate image feature from the **Feature class**
    drop-down list, which only displays image feature classes.
3.  To display selected images, select the valid image record(s) from
    the **Images** list; then click **Display** to open the
    **[Display](display_dialog_box.htm "Display Dialog Box"){#h131464
    .jumptemplate target="_self"}** dialog box where you may specify the
    name and description of the query.
4.  *Optional:*  Change the display behavior from the default **Display
    in a single legend entry** to **Display in separate legend entries**
    or **Create query without legend entry**.
5.  Click **OK** on the **Display** dialog box to generate the query and
    display the selected image record(s).

To Update Image Records

1.  Select **Manage Data \> Feature Data \> Images** to open the
    **[Images](images_dialog_box.htm "Images Dialog Box"){#h131462_2
    .jumptemplate target="_self"}** dialog box.

2.  Select an appropriate image feature from the **Feature class**
    drop-down list, which only displays image feature classes.

3.  To update a single image record with the invalid filename icon,
    select the appropriate record from the **Images** list; then click
    **Update** to open the **File Open** dialog box, from which you
    choose a valid path and filename.

4.  To update a single image record with a valid or unknown-state image
    record or multiple image records (regardless of the icon) from the
    **Images** list, select the entry or entries; then click **Update**
    to open the **Browse for Folder** dialog box from which you choose a
    valid folder.

    Once the update is finished and the dialog dismissed, the image
    entries are updated with the new folder and the warehouse is
    updated.  The **Images** list is then refreshed so that the
    appropriate icons are displayed for any updated entries.

###  {#section .heading3}

To Delete Image Records

1.  Select **Manage Data \> Feature Data \> Images** to open the
    **[Images](images_dialog_box.htm "Images Dialog Box"){#h131462_3
    .jumptemplate target="_self"}** dialog box.
2.  Select an appropriate image feature from the **Feature class**
    drop-down list, which only displays image feature classes.
3.  Select the image record(s) that you want to delete from the
    **Images** list.
4.  Click **Delete**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can also delete an image as
any other legend entry by selecting the image name on the legend using
the **Select by Legend Entry** and **Delete** commands from the **Edit**
menu.

###  {#section-1 .heading3}

To Validate Image Records

1.  Select **Manage Data \> Feature Data \> Images** to open the
    **[Images](images_dialog_box.htm "Images Dialog Box"){#h131462_4
    .jumptemplate target="_self"}** dialog box.

2.  Select an appropriate image feature from the **Feature class**
    drop-down list, which only displays image feature classes.

3.  Select the image record filename(s) you want to validate from the
    **Images** list.

4.  Click **Validate**.

    All files of the selected entries are validated and their associated
    icons are updated accordingly.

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
