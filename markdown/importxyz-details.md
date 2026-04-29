##### Import an XYZ File {#t367255 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

A file in XYZ format is a text file of TAB-delimited values having the
".xyz" extension. Each line of text represents a point, and is in the
form: X\<TAB\>Y\<TAB\>Z\<RETURN\>. The X and Y values provide a
coordinate pair that defines the location of the point, or cell, and the
Z value gives the cell data value. A CSF (Coordinate System File having
extension \".csf\") of coordinate system information for the data must
also be available.

The X and Y coordinates may be geographic, projected, or a row/column
grid system. The Z value may be either fixed point/integer or floating
point/real.

If an XYZ (text) file is not delimited using tabs, it like other
text-based files can be imported using a GeoMedia Text connection.  See
[Using a GeoMedia Text Connection to Import XYZ (Text) Data into Grid
Analysis](using_a_geomedia_text_connection_to_import_xyz_data.htm "Using a GeoMedia Text Connection to Import XYZ (Text) Data into Grid Analysis"){#h367836
.jumptemplate target="_self"} for details.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Even if the file is delimited
using tabs, you may want to consider using a GeoMedia Text connection as
the conduit for importing the data.  Using a GeoMedia Text connection to
import data into a Grid layer does offer some additional flexibility.
 For example, you can use the **[Rasterize Legend
Entries](rasterizelegendentry-details.htm "Rasterize Legend Entries"){#h367432
.jumptemplate target="_self"}** command or the **[Rasterize
Features](rasterizefeatures-details.htm "Rasterize Features"){#h367600
.jumptemplate target="_self"}** command to import the data into "any"
pre-defined Study Area or, alternatively, you can perform an attribute
query to place the text data into a query and then use the [point
collision detection
options](pointcollisiondetection.htm "Point Collision Detection"){#h367693
.jumptemplate target="_self"} within the [Raster Legend
Entries](rasterizelegendentry-details.htm "Rasterize Legend Entries"){#h367432_2
.jumptemplate target="_self"} command, or the **[Rasterize
Features](rasterizefeatures-details.htm "Rasterize Features"){#h367600_2
.jumptemplate target="_self"}** command, to control the point collision
process and import the data into "any" pre-defined Study Area.

### Inputs {#inputs .heading3}

Files of type XYZ text must be imported using the **Import single file**
option. Both a **Source file** and **Coordinate System File** must be
specified. Clicking **Next** brings up an intermediate dialog box that
requires user input before proceeding with the import process.

The **XYZ Input data** dialog box displays information taken from the
header of the import file and from the CSF, and requires further input
from the user, based on knowledge of the data being imported. The dialog
displays the name of the file being imported, the coordinate system type
defined in the CSF, and the coordinate values of the extents of the grid
layer. To view more information about the coordinate system, click
**Details**.

The user must specify:

- if the points are a collection of row/column grid points, i.e. neither
  geographic nor projected, then the Row/Column option should be
  checked;
- the units of the coordinates of the extents of the grid layer;
- the [location of the
  tie-point](tie_point_definitions.htm "Tie-point Definitions"){#h367812
  .jumptemplate target="_self"} within the cell (click the tie-point
  icon ![](o367831.png){#f367831 .hgdalloutputslinkedgeomediatemplate
  height="15" width="15" vspace="0" hspace="0" align="bottom"
  border="0"} and, in the resulting window, click to place the red
  point - upper left corner is usually default). The tie-point is the
  reference point used to correctly place the imported grid layer within
  the workspace;
- the magnitude and units of cell resolution;
- whether to replace or add values in the event of a \"Point
  Collision.\" A Point Collision occurs when an X/Y pair (i.e., cell
  coordinate pair) occurs more than once in the input file. \"Replace\"
  causes the last occurrence of the point in the file to overwrite any
  previous occurrences.\"Add\" causes the Z values of coincidental
  points to be added together in the output map layer.

When all the necessary information has been entered, **OK** will be
enabled. Clicking this button starts the import, and advances to the
second screen of the [Import
Wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}.
