##### Ordinary Kriging Example {#t367106 .heading5}

### Extrapolate the Distribution of a Sampled Phenomenon {#extrapolate-the-distribution-of-a-sampled-phenomenon .heading3}

Connect to a [warehouse](glossary.htm#o369013 "Warehouse"){#h370775
.jumptemplate target="_self"} containing the sample data points and add
the feature class to the legend.

![](o367555.png){#f367555 .hgdalloutputslinkedgeomediatemplate
height="413" width="376" vspace="0" hspace="0" align="bottom"
border="0"}

Use the **[Rasterize
Features](rasterizefeatureclass-details.htm "Rasterize Features"){#h367558
.jumptemplate target="_self"}** command to create a grid layer of data
points with unique IDs. To examine the data before running **Ordinary
Kriging**, use the **[Recode](recode-details.htm "Recode"){#h367473
.jumptemplate target="_self"}** command to assign the measurement values
from the feature attribute to the grid data points.

![](o367556.png){#f367556 .hgdalloutputslinkedgeomediatemplate
height="455" width="388" vspace="0" hspace="0" align="bottom"
border="0"}

The **Ordinary Kriging** command has two models to extrapolate a
continuous data set from a sparse data set. **Spherical** and
**Exponential** are equations used to fit to the variogram. Choose the
equation that best fits the data.

The **Result layer** shows the underlying trends in the data.

![](o367557.png){#f367557 .hgdalloutputslinkedgeomediatemplate
height="448" width="415" vspace="0" hspace="0" align="bottom"
border="0"}

[Ordinary
Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453
.jumptemplate target="_self"}

[Ordinary Kriging
Troubleshooting](ordinarykriging-errors.htm "Ordinary Kriging Troubleshooting"){#h367553
.jumptemplate target="_self"}

####  {#section .heading4}
