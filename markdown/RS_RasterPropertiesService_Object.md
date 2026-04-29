# RasterPropertiesService Object

### Description

The **RasterPropertiesService** object is used for extracting
information from an image file and for creating a transformation matrix.
Typically, the transformation matrix is applied to a **RasterGeometry**
object and stored with the raster geometry.

Methods for the **RasterPropertiesService** object provide the following
controls for and information about an image file:

- Generate a transformation matrix used to display the image geometry in
  the Map View. The transformation matrix can be generated from the
  following: two input points, the image file header, a geo-tiff packet,
  or a geo-tie packet.
- Determine the format type (INGR, greyscale, and so forth) of an image
  file.

Properties for the **RasterPropertiesService** object provide the
following controls for and information about an image file:

- Select an image file to process.
- Return the image file information. This information includes the
  number of lines, number of overviews, aspect ratio, orientation, file
  format, type, resolution, and pixels-per-line of an image file.

### Remarks

Methods and properties for the **RasterPropertiesService** object do not
display an image in the Map View. Instead, they prepare the image for
storage in the database by generating a transformation matrix. Because
the matrix can be generated in more than one way (header, two points,
and so forth), the **RasterPropertiesService** object has methods for
determining the file type, format, and so forth.

To display the image file, do the following:

1.  Create a **RasterPropertiesService** object, select the raster file,
    determine the applicable method for generating a display matrix, and
    generate the display matrix.
2.  Create a [**RasterGeometry**](RS_RasterGeometry_Object.htm) object
    and assign the image filename, display matrix (created through the
    **RasterPropertiesService** object), and X, Y coordinates.
3.  Open a recordset and add a record to the database table containing
    the image information.
4.  Create a **GeometryStorageService** object and use it to write the
    image geometry to the open record.
5.  Update and close the recordset.
6.  Create a **LegendEntry** object and populate its properties with
    information from the database table that is applicable to the image.
7.  Append the **LegendEntry** object to the **LegendEntries** object
    owned by the Map View\'s **Legend** object. Load the data (the Map
    View may need to be refreshed).
