#### Inserting Georeferenced Images {#t131525 .heading4}

**Insert Georeferenced Images** allows you to insert one or more
georegistered images into a warehouse.  You define the coordinate system
if the chosen georeferencing mode requires the coordinate system of the
selected images to be defined externally.  All the selected images must
share the same coordinate system.  When you select a new georeference
mode, you must select the coordinate system file if the mode requires an
externally defined coordinate system.

Georeferenced placement uses the following georeferencing modes:
 Automatic (the default), GeoTIFF tags (if GeoTIFF tags are available in
the header), Intergraph GeoTie information, Intergraph header matrix,
USGS DOQ World file, Associated world file, Other with internal
coordinate system, or Other with external coordinate system.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}A coordinate system information
file is required when placing an image using the following
georeferencing methods:  World file, Intergraph header matrix, or Other
with external coordinate system.  The coordinate system you define in
the coordinate-system file describes the native coordinate system of the
image, not the coordinate system of the GeoWorkspace.  When you insert
an image into your map window, you specify the design file or
coordinate-system file to be used in the **Coordinate system file**
field.

To Insert Georeferenced Images

1.  Select **Raster \> Insert Images \> Georeferenced**.

2.  From the **Georeference mode** drop-down list on the **[Insert
    Georeferenced
    Images](insert_georeferenced_images_dialog_box.htm "Insert Georeferenced Images Dialog Box"){#h131526
    .jumptemplate target="_self"}** dialog box, select the appropriate
    mode, or leave the mode as Automatic and the software will choose
    the mode for you.  If your Georeference mode is USGS DOQ, GeoTIFF,
    Other with internal coordinate system, or GeoTie, no coordinate
    system file is required; go to Step 4.

3.  In the **Coordinate system file** field, type the name of the file
    coordinate system if one is required for the chosen georeference
    mode, or click **Browse** to select the coordinate system.

4.  In the **Folder** field, type the name of the folder that contains
    the appropriate image files, or click **Browse** to select the
    folder.

5.  *Optional*:  In the **Extensions** field, type or select from the
    drop-down list a new extension to change the default extension
    (\*.\*).  You can specify multiple extensions, separated by a
    semicolon (*\*.tif***;**\**.bmp*).

    If you enter a new extension, the **Available files** list is
    updated accordingly, and any selected image files are unselected.

6.  From the **Available files** list, select one or more files; then
    click the arrow buttons to place the selected image(s) in the
    **Selected files** field.  (All the files in the **Available files**
    field can be selected at once by using the double arrow (**\>\>**)
    button.)

7.  From the **Warehouse** drop-down list, select the read-write
    warehouse where you want to store the path(s) to the image(s).

8.  From the **Image feature classes with matching coordinate systems**
    drop-down list, select the image feature class to add the image to,
    or type a new feature class name.

9.  Select the Image display method by checking the **Add new legend
    entry for feature class** check box, or by leaving it unchecked (the
    default) to not add a new legend entry.

10. *Optional*:  If you checked the **Add new legend entry for feature
    class** check box, click on the **Style** button to display the
    **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** [dialog
    box](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
    .jumptemplate target="_self"}. This allows you to specify the image
    style to be applied to the new legend entry.

11. Click **OK** or **Apply**.

    Each selected image is added to the specified warehouse and feature
    class, using the coordinate system specified.

    If an existing feature class is chosen in the specified warehouse,
    the new images are appended to the existing feature class.

    If a new feature class is chosen, a new feature class is created in
    the specified warehouse, with the specified coordinate system.

    If you have chosen to add the feature class name to the legend, the
    images are displayed in the active map window.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- You must have a read-write warehouse connection to use this command.
- A valid image feature class must have a primary key of type
  *autonumber*. The **Interactive Image** and the **Georeferenced
  Image** commands automatically insert this key into any new image
  feature classes they create.  Image feature classes created with other
  tools are not usable unless they also have a primary key of type
  *autonumber*.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Images](131948.htm){target="_self"}                                  |
|                                                                       |
| [Inserting an Image Interactively in GeoMedia                         |
| Professional](inserting_an_image_interactively.htm){target="_self"}   |
|                                                                       |
| [Inserting Geotagged Images](992473.htm){target="_self"}              |
|                                                                       |
| [Viewing Geotagged Images](995112.htm){target="_self"}                |
|                                                                       |
| [Adjusting Image                                                      |
| Display](adjusting_image_display.htm){target="_self"}                 |
|                                                                       |
| [Viewing the Properties of an                                         |
| Image](viewing_the_properties_of_an_ima.htm){target="_self"}          |
|                                                                       |
| [Creating Image                                                       |
| Footprints](creating_image_footprints.htm){target="_self"}            |
|                                                                       |
| [Displaying Selected                                                  |
| Images](displaying_selected_images.htm){target="_self"}               |
|                                                                       |
| [Advanced Image Processing](663589.htm){target="_self"}               |
+-----------------------------------------------------------------------+
