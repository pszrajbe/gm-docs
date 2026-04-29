##### Fill Depressions Example {#t367284 .heading5}

### Preparing Digital Elevation Models for Surface or Hydrologic Analysis {#preparing-digital-elevation-models-for-surface-or-hydrologic-analysis .heading3}

The **Fill Depressions** command eliminates cells with multiple flow
directions from a single cell, cells from which flow can enter but not
exit (pits), and instances in which two or more cells to flow into each
other. These are mainly applicable to hydrological studies. Many
hydrological models assume that there is sufficient flow in the drainage
network to fill in all pits and ponds with water and that the flow will
proceed in only one direction from each cell.

**Fill Depressions** may improve the results of the surface
[interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} commands
**[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"}**
and **[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}** for certain applications. Consider applying this
command to DEMs before performing surface analysis commands such as
**[Grade](grade-details.htm "Grade"){#h367577 .jumptemplate
target="_self"}**, **[Aspect](aspect-details.htm "Aspect"){#h367578
.jumptemplate target="_self"}**,
**[Profile](inflection_angle-details.htm "Inflection/Angle"){#h367579
.jumptemplate target="_self"}**,
**[Viewshed](viewshed-details.htm "Viewshed"){#h367580 .jumptemplate
target="_self"}**, **[Buffer](buffer-details.htm "Buffer"){#h367581
.jumptemplate target="_self"}**, and
**[Distance/Cost](distancecost-details.htm "Distance/Cost"){#h367582
.jumptemplate target="_self"}** and hydrologic analysis commands such as
**[Downhill Path](downhillpath-details.htm "Downhill Path"){#h367583
.jumptemplate target="_self"}** and **[Flow
Concentration](flowconcentration-details.htm "Flow Concentration"){#h367584
.jumptemplate target="_self"}**.

[Fill
Depressions](filldepressions-details.htm "Fill Depressions"){#h367576
.jumptemplate target="_self"}
