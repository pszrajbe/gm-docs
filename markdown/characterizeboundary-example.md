##### Characterize Boundary Example {#t367381 .heading5}

### Using Characterize Boundary to Determine the Shape Characteristics of a Polygon Boundary {#using-characterize-boundary-to-determine-the-shape-characteristics-of-a-polygon-boundary .heading3}

When area features are
[rasterized](glossary.htm#o368998 "Raster"){#h369017 .jumptemplate
target="_self"}, the smooth edge of their boundaries are commonly lost
to the blocky edge inherent in grid images.

In this example, a soils map is used as the area-based **Source layer**.

![](o368227.png){#f368227 .hgdalloutputslinkedgeomediatemplate
height="268" width="421" vspace="0" hspace="0" align="bottom"
border="0"}

Each soil type has been assigned a unique value. There are 123 unique
values, or zones, in this grid layer.

![](o368228.png){#f368228 .hgdalloutputslinkedgeomediatemplate
height="323" width="450" vspace="0" hspace="0" align="bottom"
border="0"}

The **Result layer** contains the boundaries of each soil type. The
five-cell by five-cell matrix of the [Query Raster Values
tool](ControlsAndTools-Details.htm "Edit Window - Viewing Controls and Tools"){#h371602
.jumptemplate target="_self"} shows that the center cell has been
encoded with the value 6. This value represents one of the 15 specific
boundary conditions detailed above. The results of the **Characterize
Boundary** command can then be used as a **Source layer** in the
**[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command to extract specific boundary conditions.

[Characterize
Boundary](characterizeboundary-details.htm "Characterize Boundary"){#h367711
.jumptemplate target="_self"}
