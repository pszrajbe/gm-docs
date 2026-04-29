##### IDW Example {#t367099 .heading5}

### Interpolating a Continuous Surface from Semi-sparse Data {#interpolating-a-continuous-surface-from-semi-sparse-data .heading3}

Begin by connecting to a
[warehouse](glossary.htm#o369013 "Warehouse"){#h370775 .jumptemplate
target="_self"} with a feature class of contour data.

![](o367538.png){#f367538 .hgdalloutputslinkedgeomediatemplate
height="300" width="375" vspace="0" hspace="0" align="bottom"
border="0"}

Use the **[Rasterize Legend
Entry](rasterizelegendentry-details.htm "Rasterize Legend Entries"){#h367432
.jumptemplate target="_self"}** command to generate a grid layer of
raster contours with the same cell resolution as the [Study
Area](glossary.htm#o369008 "Study Area"){#h370776 .jumptemplate
target="_self"}.

![](o367539.png){#f367539 .hgdalloutputslinkedgeomediatemplate
height="300" width="375" vspace="0" hspace="0" align="bottom"
border="0"}

Normally, the **[Spline](spline-details.htm "Spline"){#h367454
.jumptemplate target="_self"}** command would be used for contour data.
However, in this case, the data points are fairly dense. The **IDW**
command works well with dense contours. In essence, it only fills gaps
in the data, rather than models a surface.

![](o367540.jpg){#f367540 .hgdalloutputslinkedgeomediatemplate
height="300" width="375" vspace="0" hspace="0" align="bottom"
border="0"}

Data interpolation invariably leads to data anomalies. To remedy this
problem, use the **[Smooth](smooth-details.htm "Smooth"){#h367546
.jumptemplate target="_self"}** command to remove or smooth out the
anomalous values and even out the continuous surface. The greater the
anomalies, the larger the search radius must be to remove them. A search
radius of seven cells is applied to the **IDW** results to smooth out
the anomalous values.

![](o367541.png){#f367541 .hgdalloutputslinkedgeomediatemplate
height="300" width="375" vspace="0" hspace="0" align="bottom"
border="0"}

Use the **[Shaded
Relief](shadedrelief-details.htm "Shaded Relief"){#h367547 .jumptemplate
target="_self"}** command to visualize the surface of the final DEM.

![FinalDEMShadedRelief](o370780.png){#f370780
.hgdalloutputslinkedgeomediatemplate height="300" width="375" vspace="0"
hspace="0" align="bottom" border="0"}

[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"}

[IDW Troubleshooting](idw-errors.htm "IDW Troubleshooting"){#h367537
.jumptemplate target="_self"}

####  {#section .heading4}
