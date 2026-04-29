##### Grade Example {#t367294 .heading5}

The **Grade** command is used for transportation and engineering
applications where knowing the steepness of the land is critical for
development. It is useful for detecting areas in which no change
(flatness) or rapid change (steepness) is occurring. It can also be used
to determine how rapidly the density of a phenomenon, such as
population, is changing.

This command is typically applied to elevation data, but can be used on
any data that is measured continuously. For example, **Grade** can
calculate the gradient of depth of precipitation, wind velocity,
barometric pressure, population density, crop yields, crime rate, or
contaminant concentration.

**Grade** does not produce surface orientation information, but works
well when used in conjunction with the
**[Aspect](aspect-details.htm "Aspect"){#h367578 .jumptemplate
target="_self"}** command, which yields surface aspect (the direction
the cell is facing).

### Using Grade to Determine Terrain Slope {#using-grade-to-determine-terrain-slope .heading3}

DEMs give a visual impression of the relief of a surface. Typically,
lower elevations are darker in color than higher elevations, creating an
impression of depth. However, more information can be derived from a DEM
by determining the variations in gradient (slope) across the mapped
surface. This has applications for engineers, landscape architects,
hydrologists, urban planners, and others.

The **Grade** (Average) command is used here to determine the average
slope of each cell.

The following grid layer, a DEM, depicts a valley in Vermont. The
brightest areas represent the highest elevations. To simplify the
figure, the zones have been grouped in the Legend window. Grouping has
no effect on the underlying data values.

![](o367921.png){#f367921 .hgdalloutputslinkedgeomediatemplate
height="284" width="491" vspace="0" hspace="0" align="bottom"
border="0"}

An ecotourism company proposes to develop this valley. One criterion for
determining camp sites and trail locations is terrain steepness. The DEM
provides only a rough idea of the locations of steep and flat areas.

The **Grade** command is used as a first step in identifying suitable
development areas. The bright areas in **Result layer** GradeMap.mfm
have the steepest gradients, and the dark areas have the least steep
gradients. In this case, the option **Return: Percent slope** has been
selected.

![](o367922.png){#f367922 .hgdalloutputslinkedgeomediatemplate
height="283" width="450" vspace="0" hspace="0" align="bottom"
border="0"}

Alternatively, the **Return: Degrees** option produces a **Result
layer** encoded with values in degrees:

![](o367923.png){#f367923 .hgdalloutputslinkedgeomediatemplate
height="283" width="497" vspace="0" hspace="0" align="bottom"
border="0"}

[Grade](grade-details.htm "Grade"){#h367577 .jumptemplate
target="_self"}

[Grade
Troubleshooting](grade-errors.htm "Grade Troubleshooting"){#h367920
.jumptemplate target="_self"}
