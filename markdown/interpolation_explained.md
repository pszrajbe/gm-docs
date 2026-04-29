### Interpolation {#t367112 .heading3}

A key advantage of grid analysis is the ability to process data over a
surface. Grid surface maps of elevation are called digital elevation
models (DEMs). They provide a continuously varying elevation surface
that represents the terrain of the area of study. DEMs can be used to
determine surface characteristics, such as slope, orientation, and
elevation. DEMs can also be used for determining true surface distances,
flow paths of fluids, and viewsheds.

### What is interpolation? {#what-is-interpolation .heading3}

In Grid analysis and processing, \"continuous\" data sets are derived
from sparse data sets through interpolation. A variety of algorithms are
used to estimate the values of cells with unknown values based on their
proximity to cells with known values. Some algorithms estimate unknown
values based on the trend in values of nearby cells relative to their
distances from the target cell.

### Who might use data interpolation? {#who-might-use-data-interpolation .heading3}

For many professionals, such as civil engineers, landscape planners,
military planners, aircraft simulation builders, radio communications
planners, visibility analysis planners, hydrologists, groundwater
hydrologists, environmental remediators, mineral explorers,
seismologists, and cartographers, data such as elevation, chemical
concentration, or intensity data are only available as contours or
discrete points; however, many types of analysis, such as terrain
modeling, hydrological modeling, or concentration prediction, require
continuous data sets.

### What do all those options in the command dialog box do? {#what-do-all-those-options-in-the-command-dialog-box-do .heading3}

Grid Analysis currently has three data interpolation algorithms, with
more planned for the future. The three data interpolation commands, IDW
(Inverse Distance Weighting), Ordinary Kriging, and Spline, have fairly
complex interfaces that require the user to supply several parameters.
In each case, it is assumed that the user has a good understanding of
his or her data set and of data interpolation algorithms in general. The
more knowledge the user has, the better the results of the interpolation
commands.

### IDW {#idw .heading3}

[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"}
(Inverse Distance Weighting) is a classic gravity model. For each target
cell, an interpolated value is computed based on the values of data
cells in a defined neighborhood and on the distance between each data
cell and the target cell. Two weighting methods are available. When the
Inverse weighting method is used, the interpolated value is equal to the
sum of the ratio of each data value and its distance to the target cell,
divided by the sum of the reciprocals of the distances. When the Inverse
Square weighting method is chosen, the square of the distances, rather
than the distances, are used.

![](o367586.png){#f367586 .hgdalloutputslinkedgeomediatemplate
height="106" width="468" vspace="0" hspace="0" align="bottom"
border="0"}

[Figure 1. Inverse Distance Weighting (IDW) formula]{.small}

Data points closer to the target cell contribute more to the estimated
value than do more distant values. Squaring the distance values enhances
the proximity effect. Figure 2 presents the IDW dialog box, and Table 1
provides an explanation of each option in the dialog box.

![](o367587.png){#f367587 .hgdalloutputslinkedgeomediatemplate
height="271" width="227" vspace="0" hspace="0" align="bottom"
border="0"}

[Figure 2: IDW command dialog box. Refer to Table 1 for an explanation
of the parameters.]{.small}

**Table 1: Explanations of the Inverse Distance Weighting (IDW) command
interface parameters.**

  -------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Source Layer Name                      The name of the sparse data grid layer. Unknown values are encoded as VOID. If the data is stored in a feature class, the grid layer contains indexed cells which act as pointers to the feature class.
  Source Attribute                       When the data grid layer contains pointers to a feature class, this parameter is used to select the feature class attribute to be interpolated.
  Mask Layer Name                        The name of a grid layer used to restrict the interpolation to those cells that correspond to the cells with a non-VOID value. VOID values in this layer represent cells that are not to be included in the interpolation. For example, the user might want only to interpolate cells that fall within a county.
  Mask Attribute                         When the mask grid layer contains pointers to a feature class, this parameter is used to select the feature class attribute to act as a mask.
  First Pass Grid Spacing                This value is normally set to \"1\"; however, to quickly process a very large data set, set the first pass grid spacing to a value between 2 and 10. The higher the value, the faster the results, but the lower the quality. Setting the first pass grid spacing to other than \"1\" results in a two-pass process in which a grid of values is interpolated first, and then it is used as a basis to interpolate the remaining values.
  Output Precision                       Specifies the precision, units, and data type of the output grid layer. We recommend setting the precision no higher than 100 times the precision of the input data. For example, for 10-foot contours, the output precision should be no more than 0.1 feet. A high precision value can lead to \"legend value explosion,\" which will increase the time of processing without an appreciable gain in data quality. If the data values are measured in a unit that is not available from the units drop-down list, specify \"None.\"
  Search Radius                          Specify the distance from the target cell that will be searched for known values. All known values within this radius (neighborhood) will be used to estimate the unknown value. This value should be chosen based on the density of the data and on surface variability. For relatively smooth areas, a large search radius can be used. If the area is rough (highly variable), then a smaller search radius is recommended.
  Weighting Method \"Inverse\"           Nearby values are emphasized more than distant values. Use this option if the surface is relatively smooth.
  Weighting Method \"Inverse Squared\"   Nearby values are strongly emphasized over more distant values. Use this option if the surface is rough (highly variable).
  -------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

For more information, see [IDW](idw-details.htm "IDW"){#h367452_2
.jumptemplate target="_self"}.

### Ordinary Kriging {#ordinary-kriging .heading3}

[Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453
.jumptemplate target="_self"} is a specialized interpolation algorithm
used to predict the location of a body or structure, or the extent of a
phenomenon that is continuous and discrete. For example, it can be used
to predict the location of a plume of groundwater contamination, a body
of ore, or an earthquake epicentre. It should not be used to predict a
surface, such as ground elevation or temperature.

This command applies the Ordinary Kriging method to a grid layer of
sparse data to predict unknown values based on regression trends in
irregularly distributed known values. Ordinary Kriging relies on a
variogram to determine the distance at which data points become
independent of one another. At this time there is no display of the
variogram.

A variogram summarizes the relationship between differences in pairs of
measurements and the distance of those measurement points from each
other. It is used to determine the distance (range) at which points no
longer influence one another (independence). In highly variable data,
the range is short; in data with a broad trend, the range is larger.
Figure 3 presents the Ordinary Kriging dialog box, and Table 2 provides
an explanation of each option in the dialog box.

![](o367588.png){#f367588 .hgdalloutputslinkedgeomediatemplate
height="272" width="229" vspace="0" hspace="0" align="bottom"
border="0"}

[Figure 3: Ordinary Kriging command dialog box. Refer to Table 2 for an
explanation of the parameters.]{.small}

**Table 2: Explanations of the Ordinary Kriging command interface
parameters.**

  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Source Layer Name                   The name of the sparse data grid layer. Unknown values are encoded as VOID. If the data is stored in a feature class, the grid layer contains indexed cells which act as pointers to the feature class.
  Source Attribute                    When the data grid layer contains pointers to a feature class, this parameter is used to select the feature class attribute to be interpolated.
  Mask Layer Name                     The name of a grid layer used to restrict the interpolation to those cells that correspond to the cells with a non-VOID value. VOID values in this layer represent cells that are not to be included in the interpolation. For example, the user might want only to interpolate cells that fall within a county.
  Mask Attribute                      When the mask grid layer contains pointers to a feature class, this parameter is used to select the feature class attribute to act as a mask.
  Output Precision                    Specifies the precision, units, and data type of the output grid layer. We recommend setting the precision no higher than 100 times the precision of the input data. For example, for 10 ppm, the output precision should be no more than 0.1 ppm. A high precision value can lead to \"legend value explosion,\" which will increase the time of processing without an appreciable gain in data quality. If the data values are measured in a unit that is not available from the units drop-down list, specify \"None.\"
  Data Model: Spherical/Exponential   Apply either a spherical model or an exponential model to fit a line to the variogram. This line will be used to predict the unknown value based on distance to the known values defined by the Range parameter. If the user plots the variogram of the data in a third party application, the choice of data model can be determined by fitting one of these models to data points.
  Range                               The distance, in number of cells, at which the data points become independent. By default, this is the length of the map, meaning that all points are spatially correlated. This value should be chosen based on the density of the data and on surface variability. For relatively smooth areas, a large range can be used. If the area is rough (highly variable), then a smaller range is recommended. If the user plots the variogram of the data in a third party application, the range can be determined by identifying the distance at which the sill occurs.
  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

For more information, see [Ordinary
Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453_2
.jumptemplate target="_self"}

### Spline {#spline .heading3}

The **[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}** command is used to interpolate a continuous surface
from sparse data points using the Completely Regularized Spline method
of Mitasova and Mitas (1993). It is a variant of the Thin Plate Spline
(TPS).

The command models the behaviour of a material with a specified amount
of tension as it is draped over a set of known points. Unknown values
are determined by plotting their position on the surface. Figure 4
presents the Spline dialog box, and Table 3 provides an explanation of
each option in the dialog box.

 ![](o367589.png){#f367589 .hgdalloutputslinkedgeomediatemplate
height="268" width="225" vspace="0" hspace="0" align="bottom"
border="0"}

[Figure 4: Spline command dialog box. Refer to Table 3 for an
explanation of the parameters.]{.small}

**Table 3: Explanations of the Spline command interface parameters.**

  -------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Source Layer Name    The name of the sparse data grid layer. Unknown values are encoded as VOID. If the data is stored in a feature class, the grid layer contains indexed cells which act as pointers to the feature class.
  Source Attribute     When the data grid layer contains pointers to a feature class, this parameter is used to select the feature class attribute to be interpolated.
  Mask Layer Name      The name of a grid layer used to restrict the interpolation to those cells that correspond to the cells with a non-VOID value. VOID values in this layer represent cells that are not to be included in the interpolation. For example, the user might want only to interpolate cells that fall within a county.
  Mask Attribute       When the mask grid layer contains pointers to a feature class, this parameter is used to select the feature class attribute to act as a mask.
  Block Radius         The radius of a square, in cells, within which the Spline equation is computed and applied to all VOID cells in the block. The larger the value, the faster the operation, but the blockier the results. A radius of \"0\" calculates a new spline for every cell on the map. A radius of \"1\" calculates an equation and applies it to a 3x3 square, a radius of \"2\" calculates an equation and applies it to a 5x5 square, and so on. Values larger than \"2\" typically produce unusable results.
  Overlap Radius       The radius of the square, beyond the Block Radius, in which the **Spline** command will search for values to calculate the equation of the spline.
  Sufficient Samples   The number of non-VOID values inside the Block Radius plus Overlap Radius window that is sufficient to calculate the Spline equation. The command searches the window until the Sufficient Samples number of data points are found. When the window contains fewer than the Sufficient Samples number of non-VOID values, the Spline is computed using the lesser number of input values.
  Tension              Defines the behaviour of the spline as it is draped over the known points. Decreasing the tension value (0\<t\<1) makes the model behave as a flexible membrane (resulting in values that approach the local average), while increasing the tension value (t\>1) makes the model behave as a stiff metal sheet (resulting in values that approach the regional average).
  Output Precision     Specifies the precision, units, and data type of the output grid layer. We recommend setting the precision no higher than 100 times the precision of the input data. For example, for 10 foot contours, the output precision should be no more than 0.1 feet. A high precision value can lead to \"legend value explosion,\" which will increase the time of processing without an appreciable gain in data quality. If the data values are measured in a unit that is not available from the units drop-down list, specify \"None.\"
  -------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

For more information, see
[Spline](spline-details.htm "Spline"){#h367454_2 .jumptemplate
target="_self"}.

### How do I know when to use which interpolation command? {#how-do-i-know-when-to-use-which-interpolation-command .heading3}

Users who are unsure of which interpolation method to use should consult
the Grid Analysis help topics in the *GeoMedia Help*: **Start \>
\<aVersion \> \> Help**.

Users may also wish to consult a spatial statistician to engage the
services of to assist in developing the best quality data set for
interpolation and to maximize the interpolation results.

The following are \"rules of thumb\" for Grid Analysis users who are
already experienced with raster GIS and who have a good knowledge of the
limitations of their data set:

### IDW {#idw-1 .heading3}

- Use for high density and/or regularly spaced data points, such as
  elevation data, temperature data, rainfall data, or data from any
  continuously varying surface.
- Use to fill in small gaps in satellite data, airphoto mosaics, or DEM
  mosaics.
- Use when there is a low degree of confidence in the exactness of the
  original data.

### Ordinary Kriging {#ordinary-kriging-1 .heading3}

- Use for very sparse data (\<1000 data points), such as core samples,
  well logs, ground water measurements, seismic recordings, clustered
  data, and random points.
- Use when the distance at which data points become independent is
  known.
- Use for spatially correlated data or data for which there is a trend
  (ground water plumes, ore or other geostratigraphic bodies, seismic
  measurements, etc.).
- Use when there is a high degree of confidence in the exactness of the
  original data.
- Use to predict (interpolate or extrapolate) the distribution or
  structure of a phenomenon.

### Spline {#spline-1 .heading3}

- Use to interpolate continuous surfaces from well distributed, sparse
  to very sparse, data. Data should be thinned if it is too dense or if
  there are a lot of redundant values, such as along rasterized
  contours.
- Use to model a continuous surface from sparse data based on general
  trends (that is, relatively smooth results) in the surface, rather
  than exactly predicting specific points.

### Should I use a combination of commands? {#should-i-use-a-combination-of-commands .heading3}

It is rare to be able to use the interpolation commands independent of
other Grid Analysis commands. Other Grid Analysis commands are commonly
used to pre- and post-process grid layers as part of data interpolation.
The following commands are most commonly used with the Interpolation
commands:

- **[Random Sample](random-details.htm "Random Sample"){#h367554
  .jumptemplate target="_self"}**: to reduce the number of data points,
  particularly if there are a lot of redundant points.
- **[Local Scan](localscan-details.htm "Local Scan"){#h367603
  .jumptemplate target="_self"}**: to smooth the interpolated results
  prior to data analysis.
- **[Detect Edges](detectedges-details.htm "Detect Edges"){#h367598
  .jumptemplate target="_self"}**: to search for anomalies, such as
  edges or noise.

### How do I make a mask to speed up processing? {#how-do-i-make-a-mask-to-speed-up-processing .heading3}

Often, there are areas of the input map for which the user does not want
to interpolate values (for example, lakes, neighboring counties, areas
for which there is already more reliable data). A masking grid layer can
be specified to omit those cells from the interpolation. Only those
cells of the input map that correspond spatially with non-VOID cells of
the mask map are included in the interpolation. Cells corresponding to
the VOID cells of the mask map are ignored. Figure 6 depicts an example
of a masking grid layer.

![](o367591.png){#f367591 .hgdalloutputslinkedgeomediatemplate
height="196" width="284" vspace="0" hspace="0" align="bottom"
border="0"}

[Figure 6: A mask map. VOID cells are colored white, and non-VOID cells
are colored black for visualization purposes. Cells with the value VOID
will be left out of the interpolation.]{.small}

Mask grid layers can be created in many different ways:

- Draw the mask using the [Edit
  Window](editwindow-details.htm "Edit"){#h367599 .jumptemplate
  target="_self"} drawing tools.
- [Rasterize a feature
  class](rasterizefeatures-details.htm "Rasterize Features"){#h367600
  .jumptemplate target="_self"} containing a polygon or polygons
  defining the mask area.
- Use the **[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
  target="_self"}** command on an existing grid layer containing regions
  that define the mask.

An alternative to masking out a region is to use the
**[Subscene](subscenedetails.htm "Subscene"){#h367601 .jumptemplate
target="_self"}** command to crop the data to encompass only the area of
interest.

### Are there any \"gotchas\"? {#are-there-any-gotchas .heading3}

Data interpolation, by its very nature, is fraught with \"gotchas\"
(common mistakes based on invalid assumptions). The user must understand
the limitations of the data interpolation methods and of the data used
as the basis for interpolation. Be aware that data interpolation is
merely an estimation based on probability. The results are only as
reliable as the input data and the applicability of the interpolation
method. If poor quality data is used, poor quality estimations will
result. The user should \"ground truth\" results before using them to
make decisions that may have social or economic consequences.

Many users try to generate DEMs (Digital Elevation Models) from contour
data with the assumption that contours are a highly accurate and
reliable data source. In fact, most contour layers are just estimations
and generalizations, making their reliability as a data source quite
low.

It is absolutely critical that the user choose the appropriate cell
resolution for the interpolation. If data points are separated by 100
meters or more, do not expect to obtain sub-meter accuracy in the
interpolated results.

The **Spline** command has a limitation that IDW and Kriging do not. The
Spline algorithm generates a curved surface that may result in changes
to surface volumes compared to other interpolation techniques.

### Is my data suitable for my intended application? {#is-my-data-suitable-for-my-intended-application .heading3}

One of the most common problems in Grid analysis based on surfaces or
distributions estimated from sparse data is that the data from which the
interpolated surface was created is either of poor quality or is not
precise enough for the intended application. The results of
interpolation of these unsuitable data sets are then used to make
important decisions that affect people\'s lives or livelihoods.

Data that was sampled at low resolution (e.g., USGS SDTS 30m DEMs)
should not be used for high-resolution analysis (e.g., 1m). Some
analysts try to use data that was originally sampled at low resolution
to perform high-resolution analysis. The lower the resolution of a grid
data set, the more uncertain the value at any given location. This
uncertainty is compounded when unknown values are interpolated from
low-resolution data.

Interpolating from contours presents many problems. Most contours are
best estimates of the location of the isoline (contour line). This
uncertainty is compounded when the contour lines are rasterized,
particularly at low resolution. A contour line is an infinitely thin
line, whereas a grid cell spreads that infinitely thin line over an area
that is as broad as the cell resolution. Rasterized contour lines tend
to \"flood\" the interpolation equations with too many redundant values,
leading to terracing or over/under estimates of the unknown
inter-contour cell values.

Before applying a data interpolation command, the user should be aware
of the positional accuracy and measured precision and accuracy of the
input data. If the user is uncertain of the data collection method, then
the user should be cautious when applying the results.

None of the three interpolation methods currently available with Grid
Analysis can handle anisotropic (a phenomenon having different
properties in different directions) data; this is particularly true of
the **Ordinary Kriging** command, which should only be applied to
isotropic data. Future releases of Grid Analysis will contain
interpolation commands that can handle anisotropic data.

### What can I do to make my data suitable? {#what-can-i-do-to-make-my-data-suitable .heading3}

The short answer to this question is \"nothing.\" It is not really
possible to \"fix\" bad data. However, the quality of the interpolated
output from poor quality data can be improved.

For contour data, use the **[Random
Sample](random-details.htm "Random Sample"){#h367554_2 .jumptemplate
target="_self"}** command to extract approximately 1/3 to 1/10 of the
number of data points. This will reduce the data redundancy inherent
with rasterized contour data.

With most Grid Analysis commands, if the input data is of type fixed,
the output data will be of type fixed. Fixed point data may not provide
sufficient precision to estimate a continually varying surface of values
between the known data points. Use the
**[Calculator](calculator-details.htm "Calculator"){#h367433
.jumptemplate target="_self"}** command to \"float\" the fixed point
input values before running an interpolation command. When applying an
interpolation command to the new floating point values, use the
precision control field to set the number of decimal places to give no
more than two orders of magnitude greater precision than the original
fixed point data.

Change the scale of the analysis. If 30-meter data is all that is
available, then change the scale of the analysis to 30 meters or more.

Obtain better data. This is often a costly option, but may result in
savings in the long run if the results of the interpolation and
subsequent analysis are more accurate.

### How do I determine the optimum settings before running the interpolation? {#how-do-i-determine-the-optimum-settings-before-running-the-interpolation .heading3}

By their nature, interpolation commands require a considerable amount of
time to execute. Unfortunately, the settings for each command often
require some fine tuning before acceptable results can be achieved. This
may involve running the command several times until satisfactory results
are achieved. Running an interpolation command multiple times on a large
data set is usually too time consuming to be an acceptable way of
determining the correct setting values.

One way to test different settings quickly is to extract a small
representative area of the input data grid layer and to run the
interpolation command multiple times on that, refining the settings with
each execution. To do this, use the
**[Subscene](subscenedetails.htm "Subscene"){#h367601_2 .jumptemplate
target="_self"}** command. To use Subscene, a layer where non-VOID cells
represents the region of interest is required as a reference. This layer
can come from a rasterized feature class, a new grid layer, or an
existing grid layer defining a subarea of the data grid layer.

### Simple methods for analyzing the results of your interpolation {#simple-methods-for-analyzing-the-results-of-your-interpolation .heading3}

At first glance, interpolation results can look good; however, further
analysis may reveal anomalies in the data that make the results
unusable. There are three very simple techniques to determine the
quality of interpolation results:

- Change the color sequence.
- Hi-pass filter the results.
- Generate a shaded relief layer.

#### Color sequences {#color-sequences .heading4}

A simple change to the [color
sequence](legendwindow-details.htm "Legend Window"){#h367602
.jumptemplate target="_self"} of a grid layer can emphasize changes in
the data and reveal anomalies. Color sequences are applied in three
different distribution types along three different vectors through the
color space defined by the color sequence (refer to Figure 7).

![](o367592.png){#f367592 .hgdalloutputslinkedgeomediatemplate
height="220" width="536" vspace="0" hspace="0" align="bottom"
border="0"}

[Figure 7: Interpolation results with the default color scheme and a
color scheme that enhances data anomalies.]{.small}

To reveal data anomalies, set the color sequence to start and end at
adjacent colors on the color palette, set the Path type to either
clockwise or counterclockwise, whichever one yields the broadest
spectrum of colors, and then set the distribution to emphasize changes
in the zone area. Adjust the color sequence to test the effects of
different distributions, path types, or sequences (refer to Figure 8).

![](o367593.png){#f367593 .hgdalloutputslinkedgeomediatemplate
height="95" width="274" vspace="0" hspace="0" align="bottom" border="0"}

[Figure 8: The color sequence dialog box shows a color sequence that
emphasizes anomalies in interpolation results. The sequence runs
counterclockwise through the full width of the spectrum and is applied
based upon changes in the number of cells occupied by a given value
(zone) numerically through the legend.]{.small}

#### Detect Edges {#detect-edges .heading4}

The **[Detect Edges](detectedges-details.htm "Detect Edges"){#h367598_2
.jumptemplate target="_self"}** command has a battery of edge detection
filters that reveal edges, spikes, pits, and other data anomalies. The
Sobel filter is a good general-purpose filter for this application
(refer to Figure 9).

![](o367594.png){#f367594 .hgdalloutputslinkedgeomediatemplate
height="173" width="276" vspace="0" hspace="0" align="bottom"
border="0"}

[Figure 9: The Sobel filter reveals high frequency changes in
interpolation results, such as spikes and edges. The Sobel filter was
applied to the Spline results from figure 7.]{.small}

#### Shaded {#shaded .heading4}

The **[Shaded Relief](shadedrelief-details.htm "Shaded Relief"){#h367547
.jumptemplate target="_self"}** command creates a shaded relief layer
from elevation data by simulating the effect of shining a light across a
surface. The result will allow the user to visualize the surface quality
(refer to Figure 10). This technique need not be restricted to elevation
data.

![](o367595.png){#f367595 .hgdalloutputslinkedgeomediatemplate
height="174" width="274" vspace="0" hspace="0" align="bottom"
border="0"}

[Figure 10: The Shaded Relief command can also be used to visualize
anomalies in an interpolated continuous surface. The Shaded Relief
command was applied to the Spline results from figure 7.]{.small}

### Workflows for improving results {#workflows-for-improving-results .heading3}

#### Smoothing Results {#smoothing-results .heading4}

Interpolation algorithms do not always produce clean results. Often
minor anomalies (over/under shoots) occur when an estimated value is
much higher or lower than the surrounding values. Smoothing the
interpolation results can mitigate these extreme values. Run the
**[Scan](localscan-details.htm "Local Scan"){#h367603_2 .jumptemplate
target="_self"}** command with the Average modifier to smooth results.
Scanning window sizes of 7, 9, 11, or even 15 cells is recommended. Use
a smaller window if the original data was dense. Smoothing the results
will average values in the scanning window and may alter known values;
however, there is a large degree of uncertainty about the accuracy of
the position and value of measured or derived data points in most data
sources.

#### Data Value Range {#data-value-range .heading4}

If values of the input grid layer vary over several orders of magnitude,
take the natural logarithm of the values, run the required interpolation
operation, and then use the exponent function to convert the data back
to normal values. The LOG() and EXP() functions are available in the
[Calculator](calculator-details.htm "Calculator"){#h367433_2
.jumptemplate target="_self"}.

#### Hydrologic Modeling {#hydrologic-modeling .heading4}

For users performing hydrologic modelling, run the **[Fill
Depressions](filldepressions-details.htm "Fill Depressions"){#h367576
.jumptemplate target="_self"}** command on the interpolated DEM prior to
running the **[Downhill
Path](downhillpath-details.htm "Downhill Path"){#h367583 .jumptemplate
target="_self"}** command and other hydrology commands. Contact us for
information on hydrologic modelling in karst environments.

#### Spline Parameters {#spline-parameters .heading4}

The default values for the
**[Spline](spline-details.htm "Spline"){#h367454_3 .jumptemplate
target="_self"}** command parameters were chosen to give a good starting
point for most data sets. However, for certain cases, the parameters
should be adjusted to improve results. Increase the number of sufficient
samples for highly variable data, and decrease the number of sufficient
samples for very sparse data.

The tension parameter is perhaps the most difficult to understand and
apply effectively. Tension provides a scaling factor on horizontal
distances between known data points. In general, a lower value should be
used with widely spaced data points or with data that has low
variability, and a larger value should be used with closely spaced data
points or data with high variability. Decreasing the tension value
causes the spline to behave as an increasingly flexible membrane, while
increasing the tension value causes the spline to behave as an
increasingly rigid surface.

The default tension value of 2.0 is normalized for an average distance
of about 10 cells between data points. When the mean distance between
data points is significantly different than this, the tension value
should be adjusted and can be any floating point number greater than 0.

Selecting an appropriate tension value can be an iterative process.
Start with a tension value which, when multiplied by the mean number of
cells between data points, gives the value 10, and then evaluate the
resulting interpolation. For example, if the mean distance between data
points is approximately 100 cells, start with a tension value of 0.1.

A tension value that is too high relative to the mean distance between
data points produces interpolated values that tend toward the data mean,
punctuated by the known data points, which appear as spikes and pits. A
tension value that is too low relative to the mean distance between data
points produces interpolated values that are outside the data range,
creating peaks that are not present in the data and slopes at the edges
of the map.

Use higher tension for terrain with sharp changes in slope, and use
lower tension for relatively flat terrain. If the area contains data of
both types, use masks to perform separate, overlapping interpolations;
and then average the results.

### References {#references .heading3}

Mitasova and Mitas, 1993, Interpolation by Regularized Spline with
Tension: I. Theory and Implementation, Mathematical Geology, 25,
641-655.
