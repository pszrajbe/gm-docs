#### Adjusting Image Display {#t131413 .heading4}

To Adjust the Contrast, Brightness, or Contrast and Brightness of a
Greyscale or RGB Color Image in a Map Window

1.  Activate the [map
    window](javascript:toggleInline('130837') "map window"){#h130837
    .expandinginlinetemplate target="_self"}[ The window in which you
    view feature geometries, images and labels, as well as the North
    arrow, scale bar, and legend.]{#d130837 .expandinginline
    style="display:none"} that contains the image for which you want to
    adjust the contrast, brightness, or contrast and brightness.

2.  Double click the style key of the image feature class you want to
    change to display the **Legend Entry Properties** dialog box.

3.  Make the appropriate change; then click **Apply**.

    The changes are saved and reflected in the display of the image(s)
    in the associated map window.

    OR

    Click **Properties** to display the **Style Properties** dialog box.

4.  On the **Image Style** tab, do one of the following:

5.  Press and hold the left mouse **Contrast/Brightness** crosshair, and
    then drag the mouse to change the contrast and brightness values.

6.  Type the contrast, brightness, or contrast and brightness values.

7.  Optional: On the **Advanced** tab, change the attribute-based
    symbology.

8.  Click **OK** to dismiss the dialog box and to display the changes.

###  {#section .heading3}

To Invert the Colors of a Binary, Greyscale, or RGB Color Image in a Map
Window

1.  Activate the map window in which you want to invert the colors.

2.  Double click the style key of the image feature class you want to
    change to display the **Legend Entry Properties** dialog box.

3.  Make the appropriate change; then click **Apply**.

    The changes are saved and reflected in the display of the image(s)
    in the associated map window.

    OR

    Click **Properties** to display the **Style Properties** dialog box.

4.  On the **Image Style** tab, select **Invert Image**.

5.  Click **OK**.

###  {#section-1 .heading3}

To Define Foreground and Background Colors of a Binary Image in a Map
Window

1.  Activate the map window in which you want to define foreground and
    background colors.
2.  Double click the style key of the image feature class you want to
    change to display the **Legend Entry Properties** dialog box.
3.  Click **Properties** to display the **Style Properties** dialog box.
4.  On the **Image Style** tab, select a foreground color using the
    **Foreground color** button.
5.  Select a background color using the **Background color** button.
6.  Click **OK**.

###  {#section-2 .heading3}

To Make the Background Color of a Binary Image Transparent, or Specified
Pixel Values of a Greyscale or Color Index Image Transparent in a Map
Window

1.  Activate the map window in which you want to make the background
    color transparent.
2.  Double click the style key of the image feature class you want to
    change to display the **Legend Entry Properties** dialog box.
3.  Click **Properties** to display the **Style Properties** dialog box.
4.  On the **Image Style** tab, select **Transparent color**; then
    select the **Color** button to set the color.
5.  For greyscale or color index images, you may specify a pixel value
    or range of pixel values that will be transparent.
6.  Click **OK**.

Note: The opacity band for ECW images is recognized and honored in the
display of ECW files, eliminating the speckling that could occur around
edges. For ECW images that have an opacity band, the **Transparent
color** should be checked, and the **Color** set to black (0, 0, 0) for
opaque pixels to be displayed as transparent. Non-opaque pixels that are
black are automatically incremented by 1 so they are not displayed as
transparent.

To Select Image File Bands To Be Displayed and Set Their Display Color
Assignments

The default settings for image file bands to be displayed and their
display color assignments are *1, 2*, and *3* to display typical RGB or
RGBN format images as true color. Other common examples include *3, 2,*
and *1* to display BGR or BGRN format images as true color; *4, 1,* and
*2* to display RGBN format images as false color IR; and *4, 3,* and *2*
to display BGRN format images as false color IR.

1.  Activate the map window in which you want to make changes to the
    display color assignments.

2.  Double click the style key of the image feature class you want to
    change to display the **Legend Entry Properties** dialog box.

3.  Make the appropriate changes in the **Color band assignments** group
    box; then click **Apply**.

    The changes are saved and reflected in the display of the image(s)
    in the associated map window.

    OR

    Click **Properties** to display the **Style Properties** dialog box.

4.  On the **Image Style** tab, in the **Color band assignments** group
    box, set the image file bands and their display color assignments.

5.  Click **OK**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- This command is only available when a map window is active.

- All images under the selected legend entry will be affected by changes
  on this dialog.

- If a raster image\'s background color is set to **Transparent** and
  your printer driver does not understand ROP (Raster OPerations) codes,
  printing problems will be encountered. This is applicable for printer
  drivers for ANY operating system.

  To print raster images with a transparent background color, move the
  [legend](javascript:toggleInline('130797') "legend"){#h130797
  .expandinginlinetemplate target="_self"}[ The interactive control
  center that determines what is displayed in the map window. Through
  the legend, you control which map objects are displayed in the map
  window and how they look.]{#d130797 .expandinginline
  style="display:none"} entry for the raster image to the bottom of the
  legend, and then make sure that it is not set to **Transparent**.

  See [Changing the Display Priority of a Legend
  Entry](changing_the_display_priority_of.htm "Changing the Display Priority of a Legend Entry"){#h131185
  .jumptemplate target="_self"} for more information.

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
