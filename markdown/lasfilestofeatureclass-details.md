#### LAS Files to Feature Class {#t367333 .heading4}

On the **Grid** tab, in the **Utilities** panel, click **Grid \> LAS
Files to Feature Class.**

The **LAS Files to Feature Class** command converts [LAS-formatted LiDAR
files](glossary.htm#o369000 "LAS-Formatted LiDAR Files"){#h371745
.jumptemplate target="_self"} (LAS files) into a GeoMedia feature class
so that users can make use of this data inside the GeoMedia Desktop
suite of products.  Once the command has been selected, users can browse
to a location on disk and select the LAS files they want to process. The
user can select one or more LAS files for processing. Once the user has
selected the files they want to process, they then specify a processing
type of either **Points** or **Footprints**, a target connection, and
feature class name. When all of the parameters have been chosen, the
command either imports the information in the collection of LAS files
into the specified feature class of the specified connection (which can
in turn be used by GeoMedia Desktop commands and/or Grid Analysis
commands), or creates a collection of footprints (which can in turn be
used as input into the **[Elevation
Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h368054
.jumptemplate target="_self"}** command).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **[Create Elevation
Footprints](CreateElevationFootprints-Details.htm "Create Elevation Footprints"){#h447886
.jumptemplate target="_self"}** command also can be used to create
footprints for LAS- and LAZ-formatted LiDAR files.

### Inputs {#inputs .heading3}

The **LAS Files to Feature Class** command accepts only LAS-formatted
LiDAR files (LAS files) as input.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} All of the input LAS files must
conform to a uniform set of projection parameters. If you have a
collection of LAS files that do not conform to single unified
projection, the command will have to be invoked multiple times (i.e. one
process per unique projection).

### Outputs {#outputs .heading3}

If an **Import type** of **Points** is selected, the command outputs the
following data to a user-specified feature class:

- X and Y coordinates (output as a point geometry).
- Z, Intensity, Return, Classification, Classification flag, and
  RGBColor (for each X and Y location).
- Optionally, a source file name (used to identify the source file of
  each record).

For more information on the attributes, see [Output Point Feature
Attributes](output_point_feature_attributes.htm "Output Point Feature Attributes"){#h368055
.jumptemplate target="_self"}.

If an **Import type** of **Footprints** is selected, the command outputs
the extent information contained in the LAS file header as a polygon
geometry.  This geometry includes an attribute called **FileName**, and
this field contains a string that describes the location of the
associated LAS file.  This geometry and attribute are used as input to
the **Elevation Workbench** command (that is, users can select one or
more of these footprints and then invoke the **Elevation** **Workbench**
command to process the elevation data as a collection.  

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} It is much faster to output only
the footprints than to output all of the LiDAR points.

For more information on the attributes, see [Output Footprint Feature
Attributes](output_footprint_feature_attributes.htm "Output Footprint Feature Attributes"){#h368056
.jumptemplate target="_self"}.

### Details {#details .heading3}

**Input files** grid

This grid contains three columns specifying the **Status**, **File
name**, and **Path name** of the input LAS files.  The **Status** column
is updated during processing to show one of the following icons:

![](o368049.png){#f368049 .hgdalloutputslinkedgeomediatemplate
height="124" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

The data in all files in the grid will be converted into a single
feature class when you click **OK**.  One or more rows can be selected
using standard Windows operations. The grid is read-only, i.e. the user
cannot type files into the grid.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
 All LAS files for a single conversion process must have the same
coordinate system.

**Add:**  Invokes the **Open LiDAR Files** dialog box, which allows you
to select **LiDAR LAS (.las)** files.  All files selected via the
**Open** dialog will be displayed in the **Input files** grid.  As an
option to using **Add**, you also can drag LAS files into the grid.

**Remove:**  Removes selected files from the **Input files** grid.

**Import type**

Select whether to output points or footprints to the specified feature
class.

**Coordinate system file name** (optional)\
Type or browse to the folder location and file name of a Coordinate
System File (CSF) or Design (DGN) file.  The coordinate system selected
will be used for the result feature class.  There will be no
transformation from the coordinates in the LAS files.  If no CSF is
specified, the coordinate system in the LAS file header is used.

**Result**

**Connection**:  Select a connection from the list of read-write
connections in the current GeoWorkspace.

**Feature class**:  Specify a name for the result feature class.  The
default name is **LAS_Footprints** if the input type is **Footprints**,
or **LAS_Points** if the input type is **Points**.  If a feature class
by the specified name already exists, a number is appended to the name.
 For example, LAS_Points1, LAS_Points2, and so forth.

**Display feature class in map window:**  Check the check box to output
the results of the conversion to the map window.  The default setting
for this option is unchecked, as displaying large elevation data sets
imported as points is not recommended because the display process can be
time-consuming and can adversely affect memory usage.  When working with
points, it is recommended that you make use of spatial filters and
queries to thin the data before displaying it in the map window.

**Include file name as attribute:**  Check the check box to specify that
an additional field is appended to the output feature class.  If this
option is checked, the command will scan all input files for the largest
file name to determine and set the size of the resulting database field
that contains this information.  The file path is not included.  

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Checking this option can
dramatically expand the size of the result table.

**OK**

Clicking **OK** starts the conversion process.  The button enables only
when all the required data has been entered or selected.  All files in
the **Input files** grid will be processed regardless of whether they
are selected.

When you click **OK**, the cursor will change to an hourglass to show
that a conversion is in progress.  Additionally, the current file being
processed will have the **Status** column in the **Input files** grid
updated to reflect that it is being converted, and the status bar
displays a record count that is updated for every 1000 files processed.
 A summary log is displayed when processing is complete.

To stop a conversion that has been started, press the **ESC** key.

### Aborting {#aborting .heading3}

If you click **Cancel** or press the **ESC** key during an import
process, a message displays, \"An import is in progress, are you sure
you want to abort this process?\"  If you click **Yes**, the import
process is aborted and the summary log is displayed.

![](o368050.png){#f368050 .hgdalloutputslinkedgeomediatemplate
height="273" width="444" vspace="0" hspace="0" align="bottom"
border="0"}

When the abort process is acknowledged, all files currently written will
remain in the result feature class, but the file currently being
processed and all remaining files will not be written. In the example
shown above, the import process was aborted after the first LAS file had
already been completely written to the database (hence: Information
(09/01/2009 12:03:02 PM): Import successful for file: N1895171.las).

The remaining files (i.e. those being processed or those not yet
processed) receive a warning message and are not imported into the
database. In addition, the status icon in the **Input files** grid is
changed to the error icon ![](o368051.png){#f368051
.hgdalloutputslinkedgeomediatemplate height="16" width="17" vspace="0"
hspace="0" align="bottom" border="0"} when an import is aborted.

![](o368052.png){#f368052 .hgdalloutputslinkedgeomediatemplate
height="319" width="398" vspace="0" hspace="0" align="bottom"
border="0"}

[LAS Files to Points Feature Class
Example](las_files_to_points_feature_class-example.htm "LAS Files to Points Feature Class Example"){#h368057
.jumptemplate target="_self"}

[LAS Files to Footprints Feature Class
Example](las_files_to_footprints_feature_class-example.htm "LAS Files to Footprints Feature Class Example"){#h368058
.jumptemplate target="_self"}
