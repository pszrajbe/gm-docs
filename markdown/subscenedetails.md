#### Subscene {#t367265 .heading4}

On the **Grid** tab, in the **Study Area** panel, click **Subscene.**

The **Subscene** command creates one or more new grid layers; each new
layer has the extents defined by the non-VOID cells of the **Subscene
extent** layer, and the corresponding values of a specified data layer.
The result is equivalent to cropping the data layer(s) to the extents
defined by the **Subscene extent** layer.

### Input {#input .heading3}

The **Subscene** command takes two types of input layer: one or more
grid layers that provide data values, and a **Subscene extent** layer
that defines the extents of the result layer(s).

The extents of the result layer(s) are the minimum bounding rectangle
containing the non-VOID cells of the **Subscene extents** layer. The
most northern row with non-VOID data sets the northern edge of the
result layer (subscene), while the most western column with non-VOID
data sets the western edge. The eastern and southern extents of the
result layer(s) are similarly determined.

When the **Subscene extent layer** is specified, the layer is scanned to
identify the non-VOID cells. Depending on the size of both the Study
Area and the **Subscene extent** layer, the hourglass wait cursor may be
briefly visible during this process.

Select data grid layer(s) from the Grid layers available list using
click, SHIFT-click, or CRTL-click, then click **Add**
![](o367857.png){#f367857 .hgdalloutputslinkedgeomediatemplate
height="29" width="41" vspace="0" hspace="0" align="bottom" border="0"}
to add the layer names to the Grid layers to subscene list. Click
**Remove** ![](o367858.png){#f367858
.hgdalloutputslinkedgeomediatemplate height="29" width="41" vspace="0"
hspace="0" align="bottom" border="0"} to remove selected grid layer
name(s) from the Grid layers to subscene list. Click **Clear** to removs
all grid layer names from the Grid layers to subscene list.

### Result {#result .heading3}

The result layer(s) are grid layer(s) with the extents defined by the
**Subscene extent** layer, and data values taken from the data layer(s)
of the **Grid layers to subscene** list. Each result layer is
automatically given a name made up of the data layer name with \"\_SS\"
appended.

### Details {#details .heading3}

The output layer(s) from the **Subscene** command can be placed either
in the current Study Area, or a new Study Area. To place the subscene
layer(s) in the current Study Area, select **Place subscenes) in current
Study Area**. To place the subscene(s) in a new Study Area, click
**Place subscenes) in new Study Area**. A new Study Area name can be
entered, or the default name - the current Study Area name with \"SS\"
appended - can be accepted.

The connection, projection algorithm, and cell resolution for a new
Study Area created by the **Subscene** command are the same as those of
the current Study Area. When a new Study Area is created, it becomes the
active Study Area when the command executes.

### Example {#example .heading3}

In the image below, two grid layers are displayed in the GeoMedia map
window: DEM Mosaic and Region. The red rectangle shows the location of
the non-VOID values in the Region layer; all other cells in this layer
are transparent and have value VOID.

The **Subscene** command is run, with Region used as the **Subscene
extent** layer, and DEM Mosaic used as the data layer.

![](o367859.png){#f367859 .hgdalloutputslinkedgeomediatemplate
height="250" width="500" vspace="0" hspace="0" align="bottom"
border="0"}

The result layer, DEM Mosaic_SS, has the extents of a rectangle
containing the the non-VOID data of the **Subscene extent layer**,
Region, and its data values are the same as those of DEM Mosaic within
the boundaries of that rectangle.

![](o367860.png){#f367860 .hgdalloutputslinkedgeomediatemplate
height="251" width="500" vspace="0" hspace="0" align="bottom"
border="0"}

### How Subscene Can Be Used {#how-subscene-can-be-used .heading3}

#### Testing workflows or models in a confined area {#testing-workflows-or-models-in-a-confined-area .heading4}

The **Subscene** command is useful for creating smaller grid layer(s) to
test a workflow before running the workflow in a larger **Study Area**.
The results can be validated and the workflow parameters adjusted prior
to running the workflow on a much larger data set. This approach can
yield significant time savings, as many grid commands and workflows
require substantial time for computational processing.

#### Restricting processing to an area of interest {#restricting-processing-to-an-area-of-interest .heading4}

The **Subscene** command can be used to limit processing to an area of
interest. For instance, there is no reason to process an entire DEM if
only a small region within the DEM is of interest to the user.

[Subscene
Troubleshooting](subsceneerrors.htm "Subscene Troubleshooting"){#h367861
.jumptemplate target="_self"}
