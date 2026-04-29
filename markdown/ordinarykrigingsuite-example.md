##### Ordinary Kriging Suite Example {#t367109 .heading5}

The **Ordinary Kriging Suite** is used to analyze a sparse irregularly
spaced matrix of data points to derive an estimate of the extent of the
sampled phenomenon.

### Estimating the concentration of NA in groundwater from borehole measurements {#estimating-the-concentration-of-na-in-groundwater-from-borehole-measurements .heading3}

Begin by connecting to a warehouse containing point data such as this
ground water bore hole data from the Geological Survey of Canada from
the Ottawa area (Reproduced with the permission of the Minister of
Public Works and Government Services Canada, 2004 and Courtesy of
Natural Resources Canada, Geological Survey of Canada). Each bore hole
sample contains a measure of the concentration of NA (sodium) in ppm
(parts per million) along with measurements of other ions such as CA,
MG, and HCO~3~. Add the bore hole data to the legend then use the
**[Rasterize Legend
Entry](rasterizelegendentry-details.htm "Rasterize Legend Entries"){#h367432
.jumptemplate target="_self"}** command to create a grid layer of the
bore hole locations in your Study Area.

![](o367562.png){#f367562 .hgdalloutputslinkedgeomediatemplate
height="363" width="616" vspace="0" hspace="0" align="bottom"
border="0"}

Open the **Ordinary Kriging Suite** command. Use the Setup tab to
specify the bore hole grid layer as the **Source layer** and choose the
**Attribute** for which you wish to estimate a continuous surface. If
you wish to restrict the areal extent of the Kriging estimation, use a
mask map to specify which cells to interpolate and which to leave as
VOID. In the mask map, cells that contain a value other than VOID will
have an estimate calculated for them.

The next two areas of the Setup tab, **Variomap Parameters** and
**Variogram Types**, are used to specify parameters for the variomaps
(2D variograms) that will be viewed and interacted with in the next tab.
When summarizing data for a variogram, it is common to bin the data into
distance bins called Lags. Set the **Number of Lags** and the **Lag
Separation** to define how the data points will be binned for the
variogram. The units of the Lag Separation are set by the **Distance
units** drop-down list. The **Number of Pairs** option sets the limit on
how many pairs of points must fall in a lag for a semivariance value to
be calculated. The **Standardize Sills** option is a useful tool for
identifying outliers in the data. The semivariogram values will be
divided by the variance. If you use this option, it is recommended that
you return to this tab and turn the option off before setting the final
parameters for the variogram.

![](o367563.png){#f367563 .hgdalloutputslinkedgeomediatemplate
height="630" width="526" vspace="0" hspace="0" align="bottom"
border="0"}

The **Semivariogram** variomap is plotted by default. The other
**Variogram Types** provide alternate views of the data and help to
identify certain characteristics.

The **Ordinary Kriging Suite** produces two result maps, an estimate
layer and a variance layer. Use the **Prefix name** text field to
specify the prefix for these two layers. Use the **Precision** drop-down
list to set the precision of the estimate layer. It is recommended that
you do not set the precision higher than the confidence level of your
data.

Once you have set all the above parameters, click **Next** to proceed to
the Anisotropy tab.

The Anisotropy tab is used to view the variomap (a 2D semivariogram that
can reveal spatial patterns and asymmetries in the data). First choose a
variomap to view from the **Variomap** drop-down list. A set of
variomaps were produced when you clicked **Next** in the Setup tab. To
view the Variogram attribute, select it from the **Attribute** drop-down
list. The three attributes are **Head Mean**, **Tail Mean**, **Head
Variance**, **Tail Variance**, and **Number of Pairs**. The means give
the mean variance for each lag. The **Number of Pairs** maps the number
of pairs found in each lag. Each block in the variomap represents one
lag and is one lag wide by one lag high.

![](o367564.png){#f367564 .hgdalloutputslinkedgeomediatemplate
height="630" width="526" vspace="0" hspace="0" align="bottom"
border="0"}

Use the **Azimuth** text field to specify the direction of the major
axis of anisotropy in the data. Use the **Axis Max** and **Axis Min**
text fields to specify the distance (length) of each axis in the
distance units specified in the Setup tab. Click **Show** each time you
update the anisotropy settings to view an ellipse on the variomap
display. You can change the color sequence or the color of one or more
variance values using the variomap legend. The variomap legend functions
the same way as the Grid Analysis map edit window legend except that you
cannot change the zone values.

By default, the Setup tab Variogram parameters and types are copied to
the Anisotropy tab. You can choose to leave these defaults or change
them. The **Lag tolerance** option is 0.5 times the **Lag separation**
by default, which means that there is no lag overlap. **Lag tolerances**
larger than 0.5 times the **Lag separation** means that the bins will
overlap in the variogram.

The figure below is adapted from figure III.2 in GSLIB: Geostatistical
Software Library and User\'s Guide, Deutsch, C., V. and Journel, A., G.,
Oxford University Press, New York, 1998, p. 49. It demonstrates the
relationships among the parameters in the anisotropy tab. The thick
broken line represents one of the directions specified in the Directions
table. Lag 0 is the nugget, lag 1 is half a lag away from the nugget.
The center of lag 2 is one full lag separation from lag 0. The direction
tolerance is the angular distance on either side of the directional
vector where points will be sampled for each lag in the direction of the
vector. The bandwidth is a restriction on the directional tolerance that
restricts the lateral search distance from the direction vector.

![](o367565.png){#f367565 .hgdalloutputslinkedgeomediatemplate
height="343" width="479" vspace="0" hspace="0" align="bottom"
border="0"}

Once you have defined the anisotropy parameters and the lag search cone,
click **Next** to proceed to the Variogram tab. Choose which variogram
and direction to view then click **Show** to view the default model
based upon the parameters set in the previous tab. The bin averages are
displayed as red dots, the model as a black curve, the sill as a blue
line, the first (max) range as a broken green line, and the second (min)
range as a broken orange line. Use the + and - buttons to add or remove
structures to the model. This example shows a model with two structures.

![](o367566.png){#f367566 .hgdalloutputslinkedgeomediatemplate
height="630" width="526" vspace="0" hspace="0" align="bottom"
border="0"}

Adjust the model parameters to fit a curve through the data points. The
example below tries to fit a spherical curve to the data points in the
primary azimuth direction. The Ranges are shortened, but the model still
needs to be adjusted further.

![](o367567.png){#f367567 .hgdalloutputslinkedgeomediatemplate
height="630" width="526" vspace="0" hspace="0" align="bottom"
border="0"}

The Sill is raised slightly from the default average position, the
second range is shorted again and the Model is changed to Exponential.

![](o367568.png){#f367568 .hgdalloutputslinkedgeomediatemplate
height="630" width="526" vspace="0" hspace="0" align="bottom"
border="0"}

Change the variogram direction and adjust the parameters or add new
structures to model the behaviour in the new direction. In this case, a
spherical model is added for the minor axis direction and the sill is
averaged between the two structures.

![](o367569.png){#f367569 .hgdalloutputslinkedgeomediatemplate
height="630" width="526" vspace="0" hspace="0" align="bottom"
border="0"}

Once you are satisfied with the fit of the model, set the seach radius,
number of points to Krige, and click **OK** to execute the **Ordinary
Kriging** command.

The command produces two grid layers, an estimate layer for unknown
points:

![](o367570.png){#f367570 .hgdalloutputslinkedgeomediatemplate
height="363" width="616" vspace="0" hspace="0" align="bottom"
border="0"}

And a variance layer giving the confidence of the estimate for each
location.

![](o367571.png){#f367571 .hgdalloutputslinkedgeomediatemplate
height="363" width="616" vspace="0" hspace="0" align="bottom"
border="0"}

[Link to Command
Details](ordinarykrigingsuite-details.htm "Ordinary Kriging Suite"){#h367573
.jumptemplate target="_self"}
