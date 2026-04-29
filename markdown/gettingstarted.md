### Getting Started {#t367051 .heading3}

Grid Analysis Necessities

Grid Analysis requires three basic elements.

- a GeoWorkspace with a connection to a read/write warehouse
- an active Study Area
- one or more grid layers

A GeoWorkspace with a Connection to a Read/Write Warehouse

Grid Analysis requires a GeoWorkspace with a connection to a
**read/write warehouse**. Grid information is automatically written to
the warehouse as grid layers are imported, created, edited, and
analyzed.

Grid Analysis users typically connect to a warehouse with vector data,
and use vector and grid data together. However, grid analysis can take
place in the absence of vector data, using an empty read/write
warehouse. Grid Analysis supports Study Area storage in Access and SQL
Server read/write connections, and can read-only from all GeoMedia
supported warehouse types.

An Active Study Area

A [Study Area](StudyArea.htm "Study Area"){#h372126 .jumptemplate
target="_self"} is used to manage and organize grid layers. A Study Area
specifies the geographic projection and coordinates, the cell
resolution, and the geographic location and potential extent of all grid
layers belonging to it.

A Study Area belongs to a GeoMedia connection, and information about it
is stored in the warehouse. A connection may have more than one Study
Area, but only one Study Area can be active at a time.

All grid analysis functions require an active Study Area. A Study Area
is made active when you:

- Create a new Study Area using the **[Define
  New](definenew-details.htm "Define a New Study Area"){#h367429
  .jumptemplate target="_self"}** command
- Create a new Study Area when
  [importing](importfile-details.htm "Import Files Overview"){#h367430
  .jumptemplate target="_self"} a grid layer**,** or
- [Select](select-details.htm "Select a Study Area"){#h367431
  .jumptemplate target="_self"} an existing Study Area

One or More Grid Layers

There are several ways to add a grid layer to a Study Area, making it
available for use.

- [Import](importfile-details.htm "Import Files Overview"){#h367430_2
  .jumptemplate target="_self"} a grid layer**.** You can import these
  file formats: USGS SDTS DEM, (\*.dem), Grid Analysis native format
  (\*.mfm), DTED (\*.dtd), Intergraph GRD (\*.grd),and GeoTIFF (\*.tif).
  Files must be geo-referenced, with a coordinate system valid for
  GeoMedia.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not
supported.

- Rasterize GeoMedia feature classes and queries, creating a grid layer.
- Use the grid layer
  [Calculator](calculator-details.htm "Calculator"){#h367433
  .jumptemplate target="_self"} and grid analysis commands to produce
  new grid layers.
- [Copy and
  reproject](reprojectcopy-details.htm "Reproject/Copy to a Study Area"){#h367434
  .jumptemplate target="_self"} a grid layer from one Study Area to
  another.
- Create a [new](newlayer-details.htm "New"){#h367435 .jumptemplate
  target="_self"}, blank grid layer.

A Word About Naming Grid Layers

By default, Grid Analysis names a grid layer after the command that
created it, or in the case of an imported layer, but the name of the
original file. The default names are not always helpful or useful,
particularly if you run a command multiple times. You can end up with
several similarly named grid layers.

Renaming the result layer before executing a grid command to a name that
is meaningful to you is suggested. The name could indicate what step in
a process the layer represents, what data units the data values
represent, or what parameters were set in the command dialog. This
information may prove helpful in the future or if you are passing your
work on to others.

The Grid Analysis within the GeoMedia Desktop only supports linear
measures in the
[Information](information-details.htm "Layer Information Window"){#h367436
.jumptemplate target="_self"} window for a layer. Linear units are used
to help Grid commands calculate distances accurate. If you want to store
units other than linear distance, try putting units in the
[legend](viewlegends-details.htm "View Legend..."){#h367437
.jumptemplate target="_self"} either through the legend text field or
the value format text field.

Grid layers contain a history of their creation. Use the
**[History](history-details.htm "History"){#h367438 .jumptemplate
target="_self"}** command to read the history of any layer. The history
details all the commands and associated parameters that were used to
generate the layer plus any layers that may be acted as input to a
command to create the layer.

Grid Analysis FAQ

For more information on grid layers, Study Areas, connections and
warehouses, see [Grid Analysis Frequently Asked
Questions](geomediagridfaqs.htm "Grid Analysis Frequently Asked Questions"){#h367439
.jumptemplate target="_self"}.

Grid Analysis Tutorials

There are several tutorials available:

- [Grid Analysis
  Tutorials](http://community.hexagongeospatial.com/t5/Tutorials/Grid-Analysis/ta-p/604){.jumptemplate
  target="_self"}
- [Grid Analysis with GeoMedia 3D
  Tutorials](http://community.hexagongeospatial.com/t5/Tutorials/Grid-Analysis-with-GeoMedia-3D/ta-p/601){.jumptemplate
  target="_self"}

Each tutorial includes a PDF document with background information and
step-by-step instructions. Each tutorial introduces a single workflow or
process. Start with the *Grid Analysis Tutorials \> Learning Grid
Analysis* tutorial as it is a prerequisite for all of the other
tutorials. Each of the tutorials are independent of each other.

###  {#section .heading3}
