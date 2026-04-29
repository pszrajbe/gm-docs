#### Inserting an Image Interactively in GeoMedia Professional {#t131515 .heading4}

Use **Interactive Image** to insert an image into a read-write warehouse
and use it as a logo or backdrop in your GeoWorkspace. The filename and
path of the image are stored in the selected warehouse. If the file on
disk is moved from its original location, then the stored filename and
path will become invalid. This can be corrected with the **Manage Data
\> Feature Data \> Images** command. Interactive placement requires you
to draw a fence in the map window to define the size and location of the
image.

### Before Inserting Images {#before-inserting-images .heading3}

Before inserting images, you may need to prepare files to display
subject to the following GeoMedia data requirements:

- Some image files have color bands with more than 8 bits per pixel.
  GeoMedia can use histogram data to display them with improved
  contrast. ERDAS IMG files that contain multibyte data should have a
  separate histogram file. The ImageStation Raster Utilities (ISRU)
  utility product includes a histogram utility you can use to create a
  histogram file to improve display.
- Large raster image files should be tiled and contain overviews to
  improve performance. ISRU can be used to do this.
- Color image band information is processed in RGB order by default.
  Other band orders, such as BGR, can display with unexpected colors
  because the bands are interpreted as RGB. The **Style** button or
  legend entry properties can be used to override this default behavior
  and set the color band assignments.
- Color images with more than three bands only have the first three
  bands displayed in RGB order by default. This may result in displays
  with unexpected colors. The **Style** button or legend entry
  properties can be used to override this default behavior and set the
  color band assignments.

To Insert an Image Interactively

1.  Activate a [map
    window](javascript:toggleInline('130837') "map window"){#h130837
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837 .expandinginline
    style="display:none"} .

2.  Select **Raster \>** **Insert Images \> Interactive**.

3.  Do one of the following:
    - Type the pathname and filename of the image you want to insert on
      the **[Insert Interactive
      Image](insert_interactive_image_dialog_.htm "Insert Interactive Image Dialog Box"){#h131516
      .jumptemplate target="_self"}** dialog box.
    - Click **Browse** and select the folder and filename of the image
      you want to insert in the **Browse for Image File** dialog box.
      Click **OK**.

4.  From the **Warehouse** drop-down list, select the read-write
    warehouse where you want to store the path to the image as well as
    other associated attributes.

5.  From the **Feature class** drop-down list, select the feature class
    to add the image to, or type a new feature class name. (Remember
    that all images in a single feature class must have a common
    coordinate system and interactively placed features will adopt the
    coordinate system of the GeoWorkspace, so only the image feature
    classes that have the same coordinate system as the GeoWorkspace
    will be displayed.)

6.  *Optional*:  If you typed a new feature class name, click on the
    **Style** button to display the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** [dialog
    box](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
    .jumptemplate target="_self"}. This allows you to specify the image
    style to be applied to the new legend entry.

7.  Click **OK** to load the image into the specified warehouse and
    feature class.

    The software prompts you to define a rectangle by two points in the
    active map window for the location of the image.

8.  Place the cursor over the location for one corner, press and hold
    the mouse button, and drag the cursor to the diagonally opposite
    corner.

    When you release the mouse button, the image is displayed if you
    specified a new feature class. If an existing feature class was
    specified for the image, it will not be displayed unless the
    specified feature class already has an associated legend entry. The
    aspect ratio of the image is maintained. If you specified a new
    feature class, a new image entry is added to the top of the legend
    associated with the active map window, and the path to the image is
    saved in the read-write warehouse.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- A valid image feature class must have a primary key of type
  *autonumber*. The **Insert Interactive Image** and the I**nsert
  Georeferenced Image** commands automatically insert this key into any
  new image feature classes they create.  Image feature classes created
  with other tools are not usable unless they also have a primary key of
  type **autonumber**.
- This command is only available when a map window is active.
- You must have a
  [read-write](javascript:toggleInline('130932') "read-write"){#h130932
  .expandinginlinetemplate target="_self"}[ A warehouse connection that
  allows you to view, analyze, and change the data.]{#d130932
  .expandinginline style="display:none"} warehouse
  [connection](javascript:toggleInline('130801') "connection"){#h130801
  .expandinginlinetemplate target="_self"}[ The link between a
  GeoWorkspace and a warehouse.]{#d130801 .expandinginline
  style="display:none"} to use this command.
- A placed image appears in the active window only. To display the image
  in other map windows, you must add the image to the window's legend
  using **Legend \> Properties**. See [Adding a Legend
  Entry](adding_a_legend_entry.htm "Adding a Legend Entry"){#h131061
  .jumptemplate target="_self"} for more information.
- You should avoid inserting multiple images with the same name and
  extension.
- You can place multiple copies of the same image in a
  [GeoWorkspace](javascript:toggleInline('130795') "GeoWorkspace"){#h130795
  .expandinginlinetemplate target="_self"}[   A file through which you
  view geographic data. If you are connected to a read-write warehouse,
  you can also place and manipulate data from the
  GeoWorkspace.]{#d130795 .expandinginline style="display:none"} .
- If you do not see the image you want to open, make sure the drive,
  folder, and type are correct.
- Using this command clears an existing select set.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Images](131948.htm){target="_self"}                                  |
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
| [Creating Image                                                       |
| Footprints](creating_image_footprints.htm){target="_self"}            |
|                                                                       |
| [Displaying Selected                                                  |
| Images](displaying_selected_images.htm){target="_self"}               |
|                                                                       |
| [Advanced Image Processing](663589.htm){target="_self"}               |
+-----------------------------------------------------------------------+
