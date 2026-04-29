### Warehouse files {#t1005961 .heading3}

Drag one or more warehouse files from File Explorer into any part of a
Map View, Legend View, or the Explorer window. Warehouse connections are
made to each file. If dropped into a Map View, the feature classes
within each warehouse are also displayed by default via new legend
entries added to the Map View. If dropped into a Legend View, the new
legend entries are placed at the drop location.

## Supported warehouse file types {#supported-warehouse-file-types .heading2}

The set of file types is a subset of those available through the New
Warehouse Connection command:

- *.gpkg* -- GeoPackage warehouses
- *.mdb* -- Access warehouses
- *.gdb* -- File Geodatabase warehouses (this is actually a folder
  rather than a file)
- *.shp* -- Shapefile warehouses (a folder containing one or more *.shp*
  files may also be dropped)
- *.ddc* -- GeoMedia SmartStore warehouses (a folder containing one or
  more *.ddc* files may also be dropped)
- *.kml, .kmz* -- KML warehouses
- *.xlsx, .xls, .csv, .txt* -- Excel warehouses
- *.csd* -- CAD Server Schema file warehouses
- *.pdf* -- Geospatial PDF warehouses (available only if GeoMedia PDF is
  installed)

Any combination of warehouse file types may be dropped at a single time.

A special case exists for CAD files of the following types:

- *.dwg, .dxf* -- AutoCAD files
- *.dgn* -- MicroStation files (version 8 and higher)

These files are handled as they are by the Display CAD Files command.
They are grouped by their type and location then a CAD Schema Definition
(CSD) file is created for each group. A warehouse connection is made to
each resulting CSD file.

Any combination of CAD file types may be dropped at a single time. If
there is a mix of AutoCAD and MicroStation files or a mix of files
coming from different directories then a separate connection is opened
for each type and directory. The coordinate system for each CSD
connection is determined by the first CSF or PRJ file found in the
source directory for the set of CAD files. The following behaviors
provided as options in the Display CAD Files command are used in
creating the CSD file:

- Display all levels
- Create a separate legend entry for each level
- Do not create legend entries for empty levels
- Display with native symbology

## Connection to the data {#connection-to-the-data .heading2}

If there is already a connection to the warehouse within the
GeoWorkspace, then the existing warehouse connection is used. If that
existing connection is closed, then it is reopened. Read-write warehouse
connections are attempted by default for GeoPackage, Access, and File
Geodatabase. If unable to open read-write, then a read-only connection
is attempted.

The name of each newly created warehouse connection is formed by
concatenating:

1.  The short name of the warehouse type (e.g. \"GeoPackage\")
2.  A hyphen
3.  The dropped file or folder name stripped of its path and extension
4.  If necessary, an incremented number to create a unique name among
    the warehouse connections in the GeoWorkspace

No description is set for the connection. Feature caching and AFM are
not enabled on the connection. The connection is immediately made
visible in the Explorer window.

## Display in the map {#display-in-the-map .heading2}

When a warehouse file is dropped in the Map View, its feature classes
are displayed.

Once it has been connected to within the GeoWorkspace, the legend of the
Map View is inspected to determine if there is a legend entry displaying
any given feature class. If there is, then the existing legend entry
will continue to display its features. If there is not, a new legend
entry is created to display the features. For feature classes with
multiple geometry fields, one legend entry is created per field.

All new legend entries are added at the top of the legend, and are added
with coverage feature classes first, followed by area, linear, point,
and graphic text. Each legend entry takes as its title the name of the
feature class (modified in the standard way for secondary geometry
fields), and as its style the default style definition suitable to its
geometry type.

When a warehouse file is dropped in the Legend View, new legend entries
are added just as when dropping in the Map View, except that the legend
entries are added at the location of the drop.

As a convenience for the handling of very large warehouses, or a very
large number of warehouses, the Alt keyboard modifier can be used to
only \"link\" (connect) to the warehouse without displaying any data
from it.

Similarly, when a warehouse file is dropped in the Explorer window, a
warehouse connection is made but its feature classes are not displayed.
