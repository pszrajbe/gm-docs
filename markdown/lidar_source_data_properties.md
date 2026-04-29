##### LiDAR Source Data Properties {#t367347 .heading5}

The **Elevation Workbench** can be used to process a wide variety of
elevation files; however, the **LiDAR Source Data Properties** dialog
will only be displayed when you are processing LAS- and LAZ-formatted
LiDAR data sources. The **LiDAR Source Data Properties** dialog is used
to specify LiDAR related import options, such as cell resolution, point
classification, or scan direction. This dialog can be accessed in three
ways:

1.  Using the **Tools \> Source Data \> Load from Selected Footprints**
    command (LiDAR footprints must first be selected).
2.  Double clicking the **Source Elevation Data** layer (always step one
    in the processing chain).
3.  Clicking the **Source Elevation Data** layer to select it and then
    clicking **Properties**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You cannot mix LiDAR data sources
with non-LiDAR data sources. If the system detects this condition, an
error dialog will display.

### Details {#details .heading3}

**Projection**

Use these fields to define a cell resolution and a coordinate system for
the elevation data that is being loaded.  The default cell resolution
will be the units of the coordinate system representing the elevation
data.  Once data has been loaded (by either selecting **Save to New
Study Area** or clicking **Refresh** on the **Elevation Workbench**
dialog box), the cell resolution is stored and processed as meters.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Currently only projected
coordinate systems are supported.

**Cell resolution**

Type the cell resolution value for the source elevation data.  The cell
resolution determines the size of the Grid Analysis layer.  The higher
the resolution, the larger the resulting Grid Analysis layer (more rows
and columns); the lower the resolution, the smaller the resulting Grid
Analysis layer (fewer rows and columns.)

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The LiDAR source layer must be compatible with Grid Analysis in that
  the Grid Analysis layer must be smaller than 32000 x 32000
  rows/columns (32k limit).  If you enter a cell resolution that results
  in a surface area that exceeds the 32k limit, a message box notifies
  you and asks you to specify a lower cell resolution to reduce the
  number of rows/columns.

- Ideally, when creating a continuous data set from a matrix of points,
  you do not want too many VOID cells, nor do you want too many
  coincident points (that is, multiple points falling within one cell).
  If you have too many VOID cells, you will have to rely on
  interpolation techniques to estimate a value for the VOID cells, and
  if you have too many coincident points, the system will have to
  estimate a value for these cells using the Collection handling method
  you specify. In short, you want to minimize the number of estimated
  cells in your end product.

  A good starting point is to use the resolution of the input elevation
  data to specify the cell resolution parameter. For example, if your
  elevation data was collected at a resolution of 2.25 meters, use this
  value as your cell resolution value. There is no one way to determine
  the resolution of the elevation data. However, elevation datasets are
  typically delivered with some metadata, and this metadata typically
  describes the collection resolution. Using this value should balance
  the number of non-VOID cells with the number of coincident points.
    You may also want to experiment with the following methods:  Enter
  slightly larger or slightly smaller values, and then use the Grid
  Analysis legend to determine the percentage of non-VOID cells to VOID
  cells. Additionally, you may want to use the Cell Magnifier tool to
  examine the results. Ideally, you should see only evenly distributed,
  small VOID areas that are predominantly no larger than one or two
  cells wide. These VOID areas can run as a contiguous area for a long
  distance, but should not be too wide.

**Unit**

Select a linear unit of measurement for the cell resolution value.  All
linear units available in GeoMedia Desktop are listed in this drop-down
list.  The unit you select will be converted to the horizontal unit
representing the elevation data.  For example, if you specify 2.1 meters
as the cell resolution and the horizontal storage unit of the elevation
data is survey feet, the 2.1 meters will be converted to (approximately)
6.9 storage units.

**Resolution as meters**

Displays the approximate cell resolution in meters, based on the values
entered in the **Cell resolution** and **Unit** fields.  The value shown
is truncated to the precision defined on the **Units and Formats** tab
of the **GeoWorkspace Coordinate System** dialog box.

**Change Projection**

Displays the **LiDAR Source Data Coordinate System** dialog box on which
you can change the coordinate system if needed.

**Classification options**

**Classification**

Select the classification type to be returned.  By default, all visible
items are selected.

**Type**

Select the additional types of data filtering from the following
options.

  ----------- -----------------------------------------------------------------------------------------------------------------------------------------
  Label       Description
  Synthetic   Indicates that the point was created by a technique other than LiDAR collection, such as digitized from a photogrammetric stereo model.
  Key-point   Indicates that the point is considered to be a model key-point.  This generally should not be withheld in a thinning algorithm.
  Undefined   Returns LiDAR point records that do not have a classification type encoded.
  Withheld    Indicates that this point should not be included in processing (that is, it should be deleted).
  ----------- -----------------------------------------------------------------------------------------------------------------------------------------

**Select All/Unselect All**

Click these buttons as a fast way to select or unselect all items in the
**Classification** list.

**Customize**

Opens the **Customize Classification List** dialog box on which you can
set a visibility flag and assign a label for each entry in the
**Classification** list.  This is useful for allowing elevation data
sets that contain non-standard classifications to be able to return that
data.  If you change the settings and later want to restore them all to
the initial settings, click **Default Settings**.  This resets the
display state for items 1-13 to \"checked\" and sets the labels to match
the ASPRS Standard LiDAR Point Classes table (as defined in the ASPRS
LAS Specification).  When you click **OK**, the settings are saved as a
user preference.

**Return filtering options**

**Return number/count**

Select one of the following filters for the LiDAR return data:

  ------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------
  Filter                                                        Description
  No filtering                                                  This is the default option.
  Pulses with more than one return                              This option typically returns data in areas of vegetation.
  Pulses with only one return                                   This option typically returns areas with a hard surface, such as Roads, Buildings, bare earth.
  The first return from an output pulse with multiple returns   This option typically returns highest areas of vegetation.
  The first return of an output pulse                           This option returns the first return, even if there was only one return in the output pulse.
  The last return from an output pulse with multiple returns    This option typically returns bare earth, only in areas of vegetation.
  The last return of an output pulse                            This option returns the last point detected in a given pulse, even if there was only one return.  This will typically return buildings and bare earth.
  ------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------

**Scan direction**

Select one of the following filters to be used for querying the
direction of the scanner mirror at the time of a given output pulse.

  -------------- ----------------------------------------------------------------
  **Filter**     **Description**
  No filtering   This is the default option.
  Positive       This option returns all points with a positive scan direction.
  Negative       This option returns all points with a negative scan direction.
  -------------- ----------------------------------------------------------------

**Edge of flight line**

Select a filter to be used for querying whether points are at the end of
a scan.

  ----------------- ---------------------------------------------------------------------------------------------
  **Filter**        **Description**
  No filtering      This is the default option.
  End of scan       This option returns the last point on a given scan line before the laser changes direction.
  Not end of scan   This option returns everything but the last point on a given scan line.
  ----------------- ---------------------------------------------------------------------------------------------

**Scan angle rank**

These two angles define an angular range query of the Scan Angle Rank in
the data set.  The Scan Angle Rank is defined in the LAS specification
as, \"\... the angle (rounded to the nearest integer in the absolute
value sense) at which the laser point was output from the laser system
including the roll of the aircraft.  The scan angle is within 1 degree
of accuracy from +90 to -90 degrees.  The scan angle is an angle based
on 0 degrees being Nadir, and -90 degrees to the left side of the
aircraft in the direction of flight.\"

**Left**

Type a number between -90 and 0.

**Right**

Type a number between 0 and 90.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} In some instances, the **Scan
angle rank** can exceed the LAS specification. Given this, the default
range of the **Left** and **Right** scan angles (-90 to 0 and 0 to 90)
may not yield expected results. If you think for some reason that your
data does not conform to the LAS specification, you can override the
default values. Namely, you can enter values between -126 to 0 and 0 to
126 for the **Left** and **Right** scan angles respectively.

**Output options**

**Data value return**

Select whether to return **Intensity** values or **Elevation** values.

The Intensity attribute contains the intensity value for each point. The
intensity value is used to represent the pulse return magnitude.

Specifically, in addition to collecting x, y, and z information, LiDAR
systems also have the capability to capture the pulse return magnitude
(LiDAR Intensity). LiDAR intensity values are typically expressed as
percentages and these percentage values differ depending on the type of
surface being evaluated (i.e. snow can reflect 90% while black asphalt
may only reflect 5% of the beam of light).

Intensity is defined as the ratio of strength of reflected light to that
of emitted light, and is influenced mainly by the reflectance of the
reflecting object. Reflectance varies with material characteristics as
well as the light used, and different materials have different
reflectance values. Studies have shown that intensity values have some
commonalities. For example, after researchers examined a number of LiDAR
files, the following general observations were made:

- Asphalt reflectance values fall in the 10%\~20% range,
- Grass reflectance values fall in the 50% range,
- Trees reflectance values fall in the 30%\~60% range, and
- House roofs reflectance values fall in the 20% range.

Thus, each class has a different intensity and a rough classification
can be established (i.e. you can make use of intensity values in an
elevation data set to produce an orthometric georeferenced image that
loosely represents a land use map).

![light_bulb_icon](light_bulb_icon.png){#f769381_4
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} These image maps are useful to
help provide land use context, but these images are typically used by an
analyst as ancillary data for post-processing.

The **Elevation** option returns the Z value for each point.  Elevation
is the default.

**Collision handling method**

Select one of the following options for the type of processing that will
occur when LiDAR points fall on top of each other on the raster surface.
 For example, point collisions are less likely if you select a higher
x/y resolution, and collisions are very likely if you select a low
resolution.

  ------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Method**   **Description**
  First        Encodes the first point found that falls within a cell.  If any other points are found that fall within the same cell, all the other points are discarded.
  Last         Encodes the last point found that falls within a cell.  All previous points that fell within the cell are overwritten.
  Mean         If a collision occurs, all points that fall within a single cell are added to an array.  As a post process, the system will average all points in the array and assign that average to the cell in which the collision occurred.
  Minimum      Encodes the minimum value found for all points that fall within a cell.
  Maximum      Encodes the maximum value found for all points that fall within a cell.
  ------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

For more information on collision handling methods, see [Point Collision
Detection](pointcollisiondetection.htm "Point Collision Detection"){#h367693
.jumptemplate target="_self"}.

**Data unit**

If you selected a **Data value return** type of **Elevation**, enter the
data units for the elevation value.

**OK**

If you opened this dialog box from the **Load from selected footprints**
command, when you click **OK**, a new LiDAR source layer is created with
the new elevation data.  When loading is complete, a new entry appears
in the **Process** chain field on the **Elevation** **Workbench** dialog
box, showing how many files were read and a total point count for all
files.

If you opened this dialog box from **Properties**, when you click
**OK**, the existing LiDAR source layer is updated, and all other layers
in the process chain remain intact.
