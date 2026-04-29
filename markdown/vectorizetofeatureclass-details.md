#### Vectorize to Feature {#t367189 .heading4}

On the **Grid** tab, in the **Layer** panel, click **Vectorize to
Feature.**

This command converts grid
([raster](glossary.htm#o368998 "Raster"){#h369017 .jumptemplate
target="_self"}) information to a
[vector](glossary.htm#o369012 "Vector"){#h371005 .jumptemplate
target="_self"} feature class. The features are stored in the same
connection as the current [Study
Area](glossary.htm#o369008 "Study Area"){#h370776 .jumptemplate
target="_self"}. Vectorized features can be edited and viewed in
GeoMedia Desktop, exported to other applications, used to update data in
the [warehouse](glossary.htm#o369013 "Warehouse"){#h370775 .jumptemplate
target="_self"}, or used to build queries.

The **Layer name** list lists all the grid layers in the current Study
Area. Select the grid layer to be vectorized.

Three Conversion types are available: **Point**, **Line**, and **Area**.

When **Point** is chosen, each non-VOID cell of the **Source layer**
generates a point feature in the resulting feature class. When the
**Source layer** is of fixed point data, the **Use value as key**
parameter can be **No** - in which case, the grid data values are used
as feature table keys - or, the parameter can be **Yes** - in which case
a key value is assigned to each zone, and the zone data, zone count, and
zone text are stored in the feature table. When the **Source layer** is
of floating point data, the **Use value as key parameter** must be
**No**.

When **Line** is chosen, adjacent cells or chains of cells with the same
value are considered part of a linear feature. Individual segments of
the linear feature are defined by network linkages and value
relationships using the strategy employed by the **[Characterize
Linkage](characterizelinkage-details.htm "Characterize Linkage"){#h367710
.jumptemplate target="_self"}** command. Use **Line** conversion to
convert grid layers of networks such as rivers and roads to line
features. Each line is assigned a unique ID. Any text associated with
the zone is placed in the feature table.

When **Area** is chosen, a feature class is generated for each
contiguous region on a grid layer, and the area feature assigned the
value of the grid region. Area conversion results in one of four
**Output type**s:

- **Non-Partitioned Boundary**: the boundaries of the area features are
  defined by tracing the cell boundaries of the grid regions. This
  process is the quickest, and makes the least demands on processing,
  but can result in area features with jagged boundaries.
- **Partitioned Boundary**: the boundaries of the area features are
  created by applying Dana Tomlin\'s polygon boundary partitioning
  scheme (the same partitioning scheme is used in the **[Characterize
  Boundary](characterizeboundary-details.htm "Characterize Boundary"){#h367711
  .jumptemplate target="_self"}** command.) This produces smoother,
  beveled area boundaries, with a greater number of vertices.
- **Complex Polygon Non-Partitioned Boundary**: complex polygons, with
  non-beveled boundaries.
- **Complex Polygon Partitioned Boundary**: complex polygons, with
  beveled boundaries.

The data value of each grid cell or group of cells that result in a
vector feature is stored as an attribute named \"ZoneValue\" in the
feature class attribute table.

In early versions Grid Analysis, there were no line generalization
routines, so the results of vectorization look "blocky" or jagged.  By
the addition of the following Simplify output feature option and
Threshold parameter, Grid Analysis now makes use of the GeoMedia Desktop
topological services to simplify the output data.

**Simplify output feature**

The Simplify Output Feature checkbox will only be enabled if "Line" or
"Area" type is selected in the Conversion Type dropdown.

**Threshold value**

The Threshold textbox will only allow numerical input greater than the
Study Area cell resolution.  

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Anything below the Study Area cell
resolution will result in no simplification (i.e. no points would be
removed). It is recommended that the default value be used as it tends
to yield the best results. If a larger threshold value is used, then
over simplification can result. When tabbing out of this field, an error
will be raised if the field is empty or contains non-numeric values.

**Threshold units**

The Threshold units drop-down list contains the following linear units:

- mm
- cm
- m
- km
- in
- ft
- mi

The default value for the units will be the units of the active Study
Area.

[Vectorize to Feature
Examples](vectorizetofeatureclass-examples.htm "Vectorize to Feature Examples"){#h367712
.jumptemplate target="_self"}
