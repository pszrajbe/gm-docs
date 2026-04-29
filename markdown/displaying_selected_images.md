#### Displaying Selected Images {#t131747 .heading4}

The **Display Selected Images** command displays an image from those
features in a select set that have an image geometry.  Objects in the
select set that do not have an image geometry are skipped. The **Display
Selected Images** command loads only those images that have been placed
in the select set, whether they have been placed by selection of their
footprints in a map window, their rows in a data window, or some other
technique.  To use this command, you must have a select set and an
active map window.

This command is designed to be used in conjunction with the **Image
Footprints** command, which creates image footprint polygons of an image
feature class or query, although it can also be used in other contexts.

In a typical workflow, you would use **Image Footprints** to generate
footprints (image shapes) for an image feature class.  A subset of these
footprints is placed into a select set, and an image is then displayed
through **Display Selected Images**.  Alternatively, footprints may have
been created through the **Functional Attributes** command, custom
software, or they may have been provided directly through a data server,
and so forth.  In another workflow, **Display Selected Images** may
operate without footprints, for example, through an image feature
selected in a data window.

Once all the image geometries in the select set are found, a legend
entry is created.  If image geometry from multiple feature classes are
found in the select set, multiple legend entries are created.  The title
of each legend entry will be **Selected images of** *\<X\>*,where X is
the feature class or query from the select set that contains the image
geometry.

Legend entries for a given feature are reused if they exist.  That is,
for the existing legend entry, the previous selected image is unloaded,
and the newly selected image is displayed.  This reuse allows legend
entry settings, such as transparency, to be maintained across multiple
invocations of the **Display Selected Images** command.  If there is no
matching existing legend entry, a new legend entry will be created.

Queries are not created as output.  To make a reusable named query in
the GeoWorkspace, you must use the **Select Set to Query** command.

To display a selected image

1.  Generate a select set of objects that have an image geometry.
2.  Make a map window active.
3.  Select **Raster \> Utilities \> Display Selected Images**.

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
| [Creating Image                                                       |
| Footprints](creating_image_footprints.htm){target="_self"}            |
|                                                                       |
| [Advanced Image Processing](663589.htm){target="_self"}               |
+-----------------------------------------------------------------------+
