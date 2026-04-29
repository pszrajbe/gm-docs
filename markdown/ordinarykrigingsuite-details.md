#### Ordinary Kriging Suite {#t367108 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Interpolation \>
Ordinary Kriging Suite.**

The **Ordinary Kriging Suite** is based upon the Geostatistical Software
Library (GSLIB), a set of algorithms and methods created by the
Geostatistical Research team at Stanford University (see references at
the bottom of this page). The GSLIB is a modular approach to Kriging
that analyzes and prepares sample data to be interpolated into
continuous data. The modelling requires substantial input from the user
and requires the user to be very familiar with their data and with the
practices of Geostatistics.

The **Ordinary Kriging Suite** has three tabs that walk you through the
analysis of a sparse data set to develop a Kriging model comprising one
or more structures. In the first tab you specify a grid layer of sparse
data, choose parameters for a 2D variogram (called a variomap), and
provide file names and the precision of the output layers. In the second
tab you view the variomap and determine the anisotropy ellipse that best
fits the data, then you choose what type of variograms to plot, and
define the variogram binning paramters based on the anisotropy ellipse.
In the final tab you view the variogram and build a model comprising one
or more structures, then specify the final parameters for Kriging.

### Inputs: Setup Tab {#inputs-setup-tab .heading3}

The purpose of this tab is to specify parameters for the Variomaps (2D
variograms) that are viewed and interacted with in the next tab.

**Source Layer** 

**Name/Attribute**: This is the standard interface to specify a Grid
Analysis layer and attribute. Specify a layer of sparse, irregularly
spaced data points separated by cells containing the value VOID. VOID
cells represent unknown values that are to be interpolated.

**Distance units**: Set the units for distance to be used for lags,
ranges, and the search window in all three tabs.

**Mask Layer**

**Name/Attribute**: This is the standard interface to specify a Grid
Analysis layer and attribute. The mask map will be used to specify which
cells the Ordinary Kriging algorithm will process. Cells containing a
value other than VOID will be interpolated. Cells containing the value
VOID will not be interpolated.

**Variomap Parameters**

**Number of lags**: Lags are bins for summarizing semivariogram values.
Lags are regularly spaced intervals of distance from each known point
for which semivariogram values are calculated. Set the number of lags
with this option.

**Lag Separation**: The size of each lag in units specified by the
**Distance units** parameter. If **Distance units** are in meters, ten
lags with a lag separation of 20 would create ten 20m bins for the
semivariogram, or a total of 200m.

**Number of Pairs**: The minimum number of pairs required to define a
variogram value. If a lag contains less than this specified number of
pairs, no semivariogram value will be calculated for that lag.

**Standardize Sills**: If checked, the semivariogram values will be
divided by the variance. Use this tool to look for extreme lag values.
You may want to check this option, view the variomaps in the next tab,
then come back to this tab and uncheck the option and run the variomaps
again.

**Variogram Types**

Choose from eight different experimental measures of spatial
variability/continuity. By default the Semivariogram is always created
since it is the basis for modelling the parameters for Ordinary Kriging
(refer to GSLIB pp. 44 - 47 for the details of each measure).

**Semivariogram**: This option is on by default. It is the traditional
semivariogram (half the average squared difference between two attribute
values).

**Covariance**: This is the traditional covariance as used in
statistics. The measure does not assume the mean of the tail is the same
as the mean of the head.

**Correlogram**: This is the covariance standardized by the respective
head and tail standard deviations.

**General Relative Semivariogram**: In this measure, the semivariogram
is standardized by the squared mean of the data for each lag. This
measure is resistant to data sparcity and outliers when applied to
positively skewed sample distributions. It can sometimes reveal
otherwise undetectable anisotropy.

**Pairwise Relative Semivariogram**: With this measure, each pair is
normalized by the squared average of the tail and head values. The
measure is resistant to data sparcity and outliers when applied to
positively skewed sample distributions. It may sometimes reveal
otherwise undetectable anisotropy.

**Semivariogram of Logarithms**: The semivariogram is computed on the
natural log of the original variables.

**Semimadogram**: The absolute, rather than the squared, difference
between points is taken when calculating a variogram.

**Continuous Indicator/Categorical Indicator**: The variogram is
calculated based upon an internally constructed indicator variable (for
floating point data) or categorical variable (for fixed point data).

**Result Layer**

**Prefix Name**: Use this field to specify the name that will be
appended as a prefix to the two output layers, the estimate and the
variance of the estimate.

**[Precision/Units](grade-details.htm#o370840 "Output Precision Text Box"){#h370842
.jumptemplate target="_self"}**: Set the precision of the estimated
values. Typically set the precision to 1 to 2 orders of magnitude higher
than the precision of the input data or to the confidence level of the
input values.

### Inputs: Anisotropy Tab {#inputs-anisotropy-tab .heading3}

The purpose of this tab is to specify parameters for the semivariogram
and other measures of spatial variability/continuity that are viewed and
interacted with in the next tab. Begin with the **Anisotropy** box.
Choose a 2D measure of variability from the **Variomap** drop-down list
and specify which attribute to view, then define the azimuth and length
of the major and minor axes of anisotropy in the data. To visualize the
anisotropy ellipse, click **Show**.

Next, specify the size and overlap of the lags (bins) for the
semivariogram (refer to GSLIB pp. 48 - 50).

Then, specify the orientation, size, and shape of the search cone for
each critical direction (refer to GSLIB p. 48, figure III.2).

Finally, choose from eight different experimental measures of spatial
variability/continuity. By default the Semivariogram is always created
since it is the basis for modelling the parameters for Ordinary Kriging
(refer to GSLIB pp. 44 - 47 for the details of each measure).

**Anisotropy**

**Variomap**: Select from the list of 2D plots of variability/continuity
based on the variogram types specified in the previous tab.

**Attribute**: Select from Head Mean, Head Variance, Tail Mean, Tail
Variance, or Number of Pairs. Head and tail measures are typically
inverse of each other.

**Map**: A plot of the 2D variogram (variomap). Use the variomap to
determine and visualize the parameters for the axes of anisotropy.

**Legend**: Variomap legend. Use this control to change the color of
individual values or the color sequence of the variomap.

**Azimuth**: Specify the azimuth of the major axis of anisotropy (that
is, the major direction of continuity).

**Axis Max**: Specify the length of the major axis of anisotropy. In
units of the cell resolution of the Study Area.

**Axis Min**: Specify the length of the minor axis of anisotropy. In
units of the cell resolution of the Study Area.

**Show**: Click to display a red ellipse representing the parameter
values specified above.

**Variogram Parameters**

**Number of lags**: Lags are bins for summarizing semivariogram values.
Lags are regularly spaced intervals of distance from each known point
for which semivariogram values are calculated. Set the number of lags
with this option.

**Lag Separation**: The size of each lag in **Distance units** specified
in the previous tab. If **Distance units** are in meters, ten lags with
a lag separation of 20 would create ten 20m bins for the semivariogram,
or a total of 200m.

**Lag Tolerance**: By default, this is set as equal to half the lag
separation. The radius of the distance that will be used to bin points.
The default means there is no lag (bin) overlap.

**Standardize Sills**: If checked, the semivariogram values will be
divided by the variance. Use this tool to look for extreme lag values.
You may want to check this option, view the variomaps in the next tab,
then come back to this tab, uncheck the option, and run the variomaps
again.

**Direction**

**Number**: The number of directions to plot data for the variogram.
Usually the direction of the major axis and minor axis are chosen as
minimum (select four directions). If you want two directions, specify 4
as the number of directions since both directions of each axis must be
modeled. Other directions can be modeled also. The default directions
will be symmetrical; however, it is not necessary to choose symmetrical
axes. The maximum number of directions is 10.

**Azimuth**: The vector to sample for the direction of interest.

**Tolerance**: Half window azimuth tolerance (half the lag size). If
this parameter is greater than half the lag size, then the lags will
overlap.

**Bandwidth**: The maximum acceptable horizontal deviation from the
direction vector (refer to GSLIB p. 48, figure III.2).

**Show**: Refresh the directions table.

**Variogram Types** 

Choose from eight different experimental measures of spatial
variability/continuity. By default the Semivariogram is always created
since it is the basis for modelling the parameters for Ordinary Kriging
(refer to GSLIB pp. 44 - 47 for the details of each measure).

**Semivariogram**: This option is on by default. It is the traditional
semivariogram (half the average squared difference between two attribute
values).

**Covariance**: This is the traditional covariance as used in
statistics. The measure does not assume the mean of the tail is the same
as the mean of the head.

**Correlogram**: This is the covariance standardized by the respective
head and tail standard deviations.

**General Relative Semivariogram**: In this measure, the semivariogram
is standardized by the squared mean of the data for each lag. This
measure is resistant to data sparcity and outliers when applied to
positively skewed sample distributions. It can sometimes reveal
otherwise undetectable anisotropy.

**Pairwise Relative Semivariogram**: With this measure, each pair is
normalized by the squared average of the tail and head values. The
measure is resistant to data sparcity and outliers when applied to
positively skewed sample distributions. It may sometimes reveal
otherwise undetectable anisotropy.

**Semivariogram of Logarithms**: The semivariogram is computed on the
natural log of the original variables.

**Semimadogram**: The absolute, rather than the squared, difference
between points is taken when calculating a variogram.

**Continuous Indicator/Categorical Indicator**: The variogram is
calculated based upon an internally constructed indicator variable (for
floating point data) or categorical variable (for fixed point data).

### Inputs: Variogram Tab {#inputs-variogram-tab .heading3}

The purpose of this tab is to view the variogram(s) specified in the
previous tab and define, refine, and develop the parameters for Ordinary
Kriging. The interface is based upon ideas developed in Geostatistics
for Natural Resources Evaluation and GSLIB, pp. 24 - 32 (see references
below).

Choose a variogram from the **Variogram** drop-down list, then choose a
direction to plot. Adjust the **Nugget**, **Model**, **Sill**,
**Azimuth**, and **Range** parameters to develop a model that fits the
semivariogram plot. The other plots can be used to provide additonal
information such as identifying the sill height, but models should be
developed for the plot of the semivariogram.

Use the **+/-** buttons to add or remove structures from the model. You
can develop a model with up to 10 structures. Structures are additive
and dependent upon their specified azimuths. When you have fitted a line
(model) to the semivariogram specify a **Search Radius** for each
unknown point and a **Minimum** and **Maximum** number of points with
which to perform Kriging.

**Variogram**: Choose from the list of variograms that were plotted
according to those specified in the Anisotropy tab.

**Direction**: Choose the direction to plot according to those specified
in the Anisotropy tab.

**Nugget**: Specify a Nugget value for the model. The **Nugget** and
**Sill** are additive.

**Search Radius**: Specify the search radius in **Distance units**
specified in the Setup tab to sample known values for estimating unknown
values.

**Points to Krige (Min/Max)**: Select the minimum and maximum number of
points required to fall within the search radius of an unknown point to
estimate an unknown value. If less than the minimum number of points are
found, the resulting cell will be assigned the value VOID. If more than
the maximum number of points are found in the search radius, the closest
points up to the maximum number will be used in estimating the unknown
value.

**Model**: Choose from Spherical, Exponential, Gaussian, or Power
semivariogram fitting models (refer to GSLIB, pp. 24-25, for detailed
formulae). The models are combined in a positive linear fashion.

**Sill**: Specify the Sill value of the structure. The **Sill** and
**Nugget** are additive.

**Azimuth**: Specify the azimuth of the structure. The major direction
of continuity for the structure.

**Max Range**: Specify the distance at which data points become
independent in the major direction of continuity for the structure.

**Min Range**: Specify the distance at which data points become
independent perpendicular to the max range direction for the structure.

**+/-**: Add a new structure or remove the selected structure.
Structures are additive.

**Show**: Once parameters are set, show the resulting model on the plot
of the semivariogram.

### Results {#results .heading3}

Two Grid layers are produced by the command, a Grid layer of estimates
and a Grid layer of confidence values (variance). Low variance values
mean high confidence in the corresponding estimate, while high variance
values mean low confidence in the corresponding estimate. Cells with
high variance indicate that further sampling is required in those parts
of the map.

### Details {#details .heading3}

The **Ordinary Kriging Suite** is based upon the Geostatistical Software
Library (GSLIB, see references below), a set of methods and algorithms
created by the Geostatistical Research team at Stanford University. The
GSLIB is a modular approach to Kriging that analyzes and prepares sample
data to be interpolated into continuous data. The modelling requires
substantial input from the user and requires the user to be very
familiar with their data and with the practices of Geostatistics. The
algorithm and code used in this command is completely new and unique
from the Grid Analysis **Ordinary Kriging** command.

According to the GSLIB (pp. 63), \"the Kriging algorithm provides a
minimum error-variance estimate of any unsampled value.
[Contouring](isolinegeneration-details.htm "Isolines"){#h367560
.jumptemplate target="_self"} a grid of Kriging estimates is the
traditional mapping application of Kriging. Kriging used as a mapping
algorithm is a low-pass filter that tends to smooth out details and
extreme values of the original data set.\"

The **Ordinary Kriging Suite** steps the user through an iterative and
interactive process of developing and visualizing input parameters for
the Ordinary Kriging algorithm.

The process begins with the plotting of sparse irregular data in the
form of a 2D variogram known as a variomap. The variomap generator
creates simplified 2D variograms exclusively for the determination of
the azimuth and range of the major/minor axes of the anisotropy ellipse.
You then proceed to the Variogram Modeller. The variogram generator
creates multiple 1D statistical curves, indicating the spatial
variability/continuity of a map that you view and interact with in the
variogram modeller, a control that allows you to plot different
variograms and overlay data models. The authors of GSLIB warn against
using software that automatically fits variograms and cross variograms
without user interaction.

The Variogram Modeller is used to plot a line based on the selected
model and structures. You will then fit the line to the semivariogram by
specifying the data fitting model, azimuth, range, and for each
structure and a nugget for the model. The Variogram Modeller supports
four different data fitting models:

1.  Spherical
2.  Exponential
3.  Gaussian
4.  Power

The parameters developed in the Variogram Modeller will be used as input
to the Ordinary Kriging algorithm. The Ordinary Kriging algorithm will
use the parameters as a model to interpolate a continuous surface from a
map of irregular sparse data. A map of the error (variance) will also be
produced.

### References {#references .heading3}

GSLIB: Geostatistical Software Library and User\'s Guide, Deutsch, C.,
V. and Journel, A., G., Oxford University Press, New York, 1998.

Geostatistics for Natural Resources Evaluation, Goovaerts, P., Oxford
University Press, New York, 1997.

[Ordinary Kriging Suite
Example](ordinarykrigingsuite-example.htm "Ordinary Kriging Suite Example"){#h367561
.jumptemplate target="_self"}
