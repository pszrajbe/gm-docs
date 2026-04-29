#### Creating Image Footprints {#t131745 .heading4}

The **Image Footprints** command lets you create image footprint
polygons of an image feature class or query.  You can add the query to a
map and/or data window.  If the query is added to a map window, the
command also creates a legend entry of labels based on the image file
names.  These labels are centered within the footprint polygons.  You
must have an active map window to use this command.

An image footprint is an area geometry that represents the outline of
the image.  Using image footprints when possible, rather than the images
themselves, greatly speeds display processing (panning, zooming, and so
forth).  The separate **[Display Selected
Images](displaying_selected_images.htm "Displaying Selected Images"){#h131746
.jumptemplate target="_self"}** command loads the images from selected
footprints.

To generate image footprints

1.  Select **Raster \> Utilities \> Image Footprints**.

2.  On the **[Image
    Footprints](image_footprints_dialog_box.htm "Image Footprints Dialog Box"){#h131742
    .jumptemplate target="_self"}** dialog box, select an image feature
    class, query, category, or reference feature from the **Create image
    footprints for** drop-down list.

3.  *Optional:*  Change the output **Query name** and/or
    **Description**.

4.  *Optional:*  Check the **Display footprints in map window** check
    box; then optionally change the name in the **Map window name**
    field.

5.  *Optional:*  Click **Style**, and change the default style on the
    **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box.

6.  *Optional:*  Check the **Display results in data window** check box;
    then optionally change the name in the **Data window name** field.

7.  Click **OK**.

    The dialog is dismissed, and the query is added to the queries
    folder.  The appropriate legend entries are created in the map
    window based on the settings of the check boxes.  A data window is
    created if the check box is checked.

###  {#section .heading3}

To edit an image footprints query

1.  Select **Analysis \> Attribute \> Queries**; then select an image
    footprints query on the **Queries** dialog box.
2.  Click **Properties**. 
3.  *Optional:* Change the **Query name** and/or **Description**.
4.  Click **OK**.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Images](131948.htm){target="_self"}                                  |
|                                                                       |
| [Inserting an Image Interactively in GeoMedia                         |
| Professional](inserting_an_image_interactively.htm){target="_self"}   |
|                                                                       |
| [Inserting Georeferenced                                              |
| Images](inserting_georeferenced_images.htm){target="_self"}           |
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
| [Displaying Selected                                                  |
| Images](displaying_selected_images.htm){target="_self"}               |
|                                                                       |
| [Advanced Image Processing](663589.htm){target="_self"}               |
+-----------------------------------------------------------------------+
