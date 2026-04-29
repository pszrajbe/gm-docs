### Raster Files {#t1005953 .heading3}

Drag one or more raster files from File Explorer into any part of a Map
View, Legend View, or the Explorer window. The files are attached to the
GeoWorkspace directly, without requiring a read-write warehouse
connection and creation of a raster feature class. If dropped into a Map
View, the raster data is also displayed via a new legend entry added to
the Map View. If dropped into a Legend View, the new legend entry is
placed at the drop location. If more than one file is dropped, progress
is reported on the GeoMedia application status bar. The progress is
reported through a progress bar and also by the file currently being
processed.

## Supported raster file types {#supported-raster-file-types .heading2}

The set of file types supported matches that of the Insert Georeferenced
Images command:

- *.tif, .btf*
- *.jpg, .jp2*
- *.ecw*
- *.sid*
- *.img*
- *.bmp*
- *.cot, .rle, .cit, .rgb*
- *.doq*
- *.bip*
- *.bil*

Any combination of raster file types may be dropped at a single time.

## Georeferencing {#georeferencing .heading2}

The raster files are automatically georeferenced as they are attached.
This involves the discovery and interpretation of georeferencing
information that may be native to the dropped file, and/or included in
ancillary files. Georeferencing is determined for dropped files using
the following order of precedence:

1.  Use georeferencing information within the file itself, for example
    the information embedded in GeoTIFF.
2.  Use a world file in the same folder as the raster file that has the
    same file name with the appropriate extension.
3.  Use a CSF file in the same folder as the raster file that has the
    same file name with appropriate extension.
4.  Use a CSF file in the same folder regardless of its name, if it is
    the only CSF file in the folder.
5.  Use a PRJ file in the same folder as the raster file that has the
    same file name with appropriate extension.
6.  Use a PRJ file in the same folder regardless of its name, if it is
    the only CSF file in the folder.
7.  Use a DGN file in the same folder as the raster file that has the
    same file name with appropriate extension
8.  Use a DGN file in the same folder regardless of its name, if it is
    the only CSF file in the folder

##  {#section .heading2}

## Attachment of the data {#attachment-of-the-data .heading2}

By default, raster files are attached to the GeoWorkspace in groups that
share a common coordinate reference system (CRS). When a raster file is
dropped, its CRS is examined. If a group of previously-attached raster
files sharing the same CRS already exists, then the new file is added to
that group. If there is no existing group for the CRS, then a new group
is created and the file added to it.

If the *Ctrl* keyboard modifier is pressed at the time of the drop, then
creation of a new group is forced, even if there is an existing group
sharing the CRS. This permits one set of related files to be attached as
one group, and another set of related files that happen to be in the
same CRS, to be attached as a separate group for more flexible
organization.

Dropped raster files are presented through the Explorer window under the
Attached Data branch in the tree. They are given the name \"Images\",
suffixed if necessary with an incremented number to create a unique name
among the attached groups in the GeoWorkspace -- e.g. Images, Images1,
Images2, \....

The schema for each group of attached images consists of just two
read-only fields:

- ID -- data type integer, autonumber
- Geometry -- data type gdbSpatial, subtype gdbCoverage

Groups of attached images can be displayed in a map window or a data
window through right-click of the item in the Explorer window, then
invocation of Add to Map Window or Display in Data Window.

##  {#section-1 .heading2}

## Display in the map {#display-in-the-map .heading2}

When a raster file is dropped in the Map View, it is displayed. Once it
has been attached to the GeoWorkspace, the legend of the Map View is
inspected to determine if there is a legend entry displaying the group
of attached images of which it is a part. If there is, then the existing
legend entry will automatically display the new image added to the
group. If there is not, a new legend is created and added at the top of
the legend, displaying the group of images. This legend entry is created
in the same manner as those created from the Insert Georeferenced Images
command, and takes as its name, the name of the group (e.g.
\"Images1\").

When a raster file is dropped in the Legend View, a new legend entry is
added just as when dropping in the Map View, except that the legend
entry is added at the location of the drop.

When a raster file is dropped in the Explorer window, it is not
automatically displayed. However if the group of attached raster files
to which it is assigned is already displayed, then the new file will be
displayed automatically.
