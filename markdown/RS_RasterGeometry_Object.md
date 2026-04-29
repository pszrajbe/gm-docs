# RasterGeometry Object

### Description

The **RasterGeometry** object defines the geometric characteristics of
an image. Properties for this object provide the following controls and
information for an image:

- Set or get the transformation matrix.
- Set or get the file name of the image file.
- Return the outline of the image geometry as a **PolygonGeometry**
  object.

### Remarks

Typically, a **RasterGeometry** object is used to place or receive image
geometry information into or from the database. This information
includes a transformation matrix (display data). The transformation
matrix is generated through methods of the
[**RasterPropertiesService**](RS_RasterPropertiesService_Object.htm)
object.

Image geometry data is stored and retrieved from the database through a
**GeometryStorageService** object. This object uses the
**RasterGeometry** object as a source for image geometry data entering
the database and as a receptacle for image geometry data extracted from
the database.
