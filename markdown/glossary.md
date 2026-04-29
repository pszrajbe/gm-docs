### Grid Analysis Glossary {#t367056 .heading3}

+-----------------------------------------------------------------------+
| ### In This Section {#in-this-section .relatedheading}                |
|                                                                       |
| [Arcsecond](glossary.htm#o368979){target="_self"}                     |
|                                                                       |
| [Attribute](glossary.htm#o368980){target="_self"}                     |
|                                                                       |
| [Cell](glossary.htm#o368981){target="_self"}                          |
|                                                                       |
| [Color Sequence](glossary.htm#o368982){target="_self"}                |
|                                                                       |
| [Command](glossary.htm#o368986){target="_self"}                       |
|                                                                       |
| [Conformal Projection](glossary.htm#o368987){target="_self"}          |
|                                                                       |
| [Convolution](glossary.htm#o368988){target="_self"}                   |
|                                                                       |
| [DEM](glossary.htm#o368989){target="_self"}                           |
|                                                                       |
| [Equal Area Projection](glossary.htm#o368990){target="_self"}         |
|                                                                       |
| [Euclidean Distance](glossary.htm#o368991){target="_self"}            |
|                                                                       |
| [Fixed-Point Number](glossary.htm#o368992){target="_self"}            |
|                                                                       |
| [Floating-Point Number](glossary.htm#o368993){target="_self"}         |
|                                                                       |
| [Geometry](glossary.htm#o368994){target="_self"}                      |
|                                                                       |
| [Georectification](glossary.htm#o368995){target="_self"}              |
|                                                                       |
| [Interpolation](glossary.htm#o368996){target="_self"}                 |
|                                                                       |
| [Landsat Mission](glossary.htm#o368997){target="_self"}               |
|                                                                       |
| [LAS-Formatted LiDAR Files](glossary.htm#o369000){target="_self"}     |
|                                                                       |
| [Latitude](glossary.htm#o369001){target="_self"}                      |
|                                                                       |
| [Mask Layer](glossary.htm#o369002){target="_self"}                    |
|                                                                       |
| [Mixel](glossary.htm#o369003){target="_self"}                         |
|                                                                       |
| [Projection](glossary.htm#o369004){target="_self"}                    |
|                                                                       |
| [Raster](glossary.htm#o368998){target="_self"}                        |
|                                                                       |
| [Reprojection](glossary.htm#o369005){target="_self"}                  |
|                                                                       |
| [SPOT](glossary.htm#o369006){target="_self"}                          |
|                                                                       |
| [Stratigraphy](glossary.htm#o369007){target="_self"}                  |
|                                                                       |
| [Study Area](glossary.htm#o369008){target="_self"}                    |
|                                                                       |
| [Thiessen or Voronoi polygons](glossary.htm#o369009){target="_self"}  |
|                                                                       |
| [UTM (Universal Transverse                                            |
| Mercator)](glossary.htm#o369010){target="_self"}                      |
|                                                                       |
| [Variogram](glossary.htm#o369011){target="_self"}                     |
|                                                                       |
| [Vector](glossary.htm#o369012){target="_self"}                        |
|                                                                       |
| [Warehouse](glossary.htm#o369013){target="_self"}                     |
|                                                                       |
| [Zone](glossary.htm#o368999){target="_self"}                          |
+-----------------------------------------------------------------------+

[]{#o368979}

#### Arcsecond {#t368979 .heading4}

A minute of arc, arcminute, or MOA is a unit of angular measurement,
equal to one sixtieth (1/60) of one degree.  Since one degree is defined
as one three hundred sixtieth (1/360) of a circle, 1 minute of arc is
1/21600 of the amount of arc in a closed circle.

[]{#o368980}

#### Attribute {#t368980 .heading4}

A condition in a cell. Every cell in a
[raster](glossary.htm#o368998 "Raster"){#h369017 .jumptemplate
target="_self"} layer represents some condition at the location
represented by the cell. The condition is identified by a data value
that can be nominal, ordinal, interval, or ratio. Attributes can be any
measurable or derivable quantity or quality. Examples of attributes are
population density, surface roughness, mean temperature, elevation, land
cover, dirt road, and visibility from a point.

[]{#o368981}

#### Cell {#t368981 .heading4}

A square unit representing a specified real-world area. The cell is the
fundamental unit of [raster](glossary.htm#o368998 "Raster"){#h369017_2
.jumptemplate target="_self"}-based GIS. Each cell contains a value
representing a condition at a specific location in the layer. Raster
layers are composed of a grid of cells that are referenced by their row
and column positions within the grid.

[]{#o368982}

#### Color Sequence {#t368982 .heading4}

A progression of colors (e.g., from black to white, from yellow to red)
applied to a sequence of [zone](glossary.htm#o368999 "Zone"){#h369018
.jumptemplate target="_self"} values to denote a gradation or
progression in the phenomenon being mapped.

[]{#o368986}

#### Command {#t368986 .heading4}

A user interface choice that performs a specified action on grid layer
data to produce a new grid layer. Grid Analysis commands are found on
the **Grid** tab.

[]{#o368987}

#### Conformal Projection {#t368987 .heading4}

A [projection](glossary.htm#o369004 "Projection"){#h369022 .jumptemplate
target="_self"} that sacrifices equal area characteristics for the true
shape of objects. In conformal projection, a one centimeter square will
represent varying area depending on where on the layer it is placed.

[]{#o368988}

#### Convolution {#t368988 .heading4}

A generic image-processing operation using a virtual moving window which
contains an array of coefficients or weighting factors often referred to
as a *kernel*. The output layer cell values are generated by multiplying
each coefficient in the kernel by the corresponding value in the source
layer, and summing the result. This operation is repeated for every cell
in the source layer.

[]{#o368989}

#### DEM {#t368989 .heading4}

Acronym for Digital Elevation Model. A raster-format gridded array of
elevations.

[]{#o368990}

#### Equal Area Projection {#t368990 .heading4}

A map [projection](glossary.htm#o369004 "Projection"){#h369022_2
.jumptemplate target="_self"} that distorts the shape of objects to
preserve true area representation. In equal area projection, a
one-centimeter square placed anywhere on the map will represent the same
area in the real world.

[]{#o368991}

#### Euclidean Distance {#t368991 .heading4}

The straight-line distance between two points determined by taking the
square root of the sum of the squares of the lengths of the two lines
that form a right angle when extended from the two points.

[]{#o368992}

#### Fixed-Point Number {#t368992 .heading4}

A positive or negative integer value (i.e., a value with no decimal
places). Also called a discrete datum, or an integer. 13, -100, and 0
are fixed point values.

[]{#o368993}

#### Floating-Point Number {#t368993 .heading4}

A positive or negative number with variable decimal precision.  For
example:  -123.456, 0.0, and 2500.25 are floating-point values.

[]{#o368994}

#### Geometry {#t368994 .heading4}

A spatial referencing system that allows locations and distances to be
determined. GeoMedia supports row & column, Latitude & Longitude, and
UTM geometries.

[]{#o368995}

#### Georectification {#t368995 .heading4}

The transformation of a layer to match the coordinate system geometry of
a reference layer.

[]{#o368996}

#### Interpolation {#t368996 .heading4}

The insertion of values between measured values, based on those measured
values. Often used in the construction of elevation grid layers. See the
Grid Analysis commands
**[Density](density-details.htm "Density"){#h367451 .jumptemplate
target="_self"}**, **[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate
target="_self"}**, **[Ordinary
Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453
.jumptemplate target="_self"}**, and
**[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}**.

[]{#o368997}

#### Landsat Mission {#t368997 .heading4}

A U.S. government program collecting satellite data about the earth\'s
surface in the visible and infrared parts of the spectrum.

[]{#o369000}

#### LAS-Formatted LiDAR Files {#t369000 .heading4}

LiDAR (Light Detection and Ranging) is an optical remote sensing
technology that measures properties of scattered light to find range
and/or other information of a distant target. These data are typically
distributed in a file format know as ASPRS LiDAR LAS. The ASPRS LiDAR
LAS is binary format that conforms to the ASPRS LiDAR data exchange
format standard named with an LAS extension. This file format is an open
format and thereby allows software vendors such as Intergraph
Corporation to create and ingest these files.

[]{#o369001}

#### Latitude {#t369001 .heading4}

Latitude, usually denoted symbolically by the Greek letter phi (F) gives
the location of a place on Earth north or south of the equator.  Lines
of Latitude are the horizontal lines shown running east-to-west on maps.
 Technically, latitude is an angular measurement in degrees (marked with
°) ranging from 0° at the equator (low latitude) to 90° at the poles
(90° or +90 for the North Pole and 90° or -90 for the South Pole).

[]{#o369002}

#### Mask Layer {#t369002 .heading4}

A grid layer that defines the cells in a source layer on which a command
will and will not be performed. Mask layer cells denoting cells on which
a command is to be performed will have a value. Mask layer cells
denoting cells on which the command is not to be performed will have the
value \"VOID.\"

[]{#o369003}

#### Mixel {#t369003 .heading4}

A pixel or grid cell containing multiple attributes for a single ground
extent, or an ambiguous value. Mixels often occur near the edges of
features.

[]{#o369004}

#### Projection {#t369004 .heading4}

An orderly system of meridians and parallels on a plane surface used to
portray the curved surface of terrain. A projection may be based on
mathematical formulae, or on geometric data. See also [Conformal
Projection](glossary.htm#o368987 "Conformal Projection"){#h369025
.jumptemplate target="_self"}, and [Equal Area
Projection](glossary.htm#o368990 "Equal Area Projection"){#h369024
.jumptemplate target="_self"}.

[]{#o368998}

#### Raster {#t368998 .heading4}

A grid-based data structure that breaks an image or map into square grid
cells of equal size. Each grid cell contains a value that represents a
condition that exists in the equivalent square parcel in the real world.
Raster layers are also referred to as grid layers.

[]{#o369005}

#### Reprojection {#t369005 .heading4}

The translation from one layer
[projection](glossary.htm#o369004 "Projection"){#h369022_3 .jumptemplate
target="_self"} to another.

[]{#o369006}

#### SPOT {#t369006 .heading4}

Acronym for Système pour l\'Observation de la Terre. A series of
multi-spectral remote-sensing satellites jointly developed by France,
Sweden and Belgium.

[]{#o369007}

#### Stratigraphy {#t369007 .heading4}

The branch of geology that deals with the composition, sequence, spatial
distribution, classification and correlation of sediment laid down by
water or air, and rocks formed in this manner.

[]{#o369008}

#### Study Area {#t369008 .heading4}

A unique GeoWorkspace file assigned to each project in Grid Analysis
workflows. The Study Area is used to organize and manage grid layers
with the GeoWorkspace. Study Areas specify the location and extent,
geographic projection and coordinate system, and cell resolution of the
grid layers listed in them. More than one Study Area can be defined in a
GeoWorkspace file, but only one can be active at any given time. Grid
layers can be accessed only when a Study Area has been defined and
activated.

[]{#o369009}

#### Thiessen or Voronoi polygons {#t369009 .heading4}

Polygons defined by boundaries or lines that are equidistant from a set
of data points. The boundaries define \"catchment areas\" for each
point. For example, the points could be rain gauge stations, and the
polygons could represent the areas for which the measurements would be
valid. See the Grid Analysis
[Thiessen](thiessen-details.htm "Thiessen"){#h367457 .jumptemplate
target="_self"} operation.

[]{#o369010}

#### UTM (Universal Transverse Mercator) {#t369010 .heading4}

A grid-based coordinate system that is an alternative to Latitude &
Longitude. The particular projection used to derive the UTM grid
minimizes both shape and area distortion on large-scale maps.

[]{#o369011}

#### Variogram {#t369011 .heading4}

A variogram summarizes the relationship between differences in pairs of
measurements and the distance of the corresponding points from each
other.

[]{#o369012}

#### Vector {#t369012 .heading4}

A data structure based on points, lines, and polygons. Each point has a
location and an attribute. Lines are defined by start and end points.
Areas are bounded by a series of lines and are defined by the location
of the start and end points of each line.

[]{#o369013}

#### Warehouse {#t369013 .heading4}

A database in which information and grid layers associated with each
Study Area are automatically stored.

[]{#o368999}

#### Zone {#t368999 .heading4}

All of the cells in a grid layer that have the same value. A zone can be
a single contiguous region, several disjointed regions, or a scattering
of individual cells. Each zone is represented by a single legend entry.
