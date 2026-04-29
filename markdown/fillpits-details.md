#### Fill Pits {#t367286 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \> Fill
Pits.**

The **Fill Pits** command produces a Digital Elevation Model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}) free from single-cell \"pits\" (cells having data value
less than any of the eight adjacent cells).

### Inputs {#inputs .heading3}

The **Fill Pits** command takes as **Source layer** a Digital Elevation
Model (DEM). The **Fill Pits** command should be run on the results of
the surface interpolation commands
**[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"}**
and **[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}**, as the interpolation process can introduce anomalies
that **Fill Pits** will mitigate or correct.

### Results {#results .heading3}

The Result layer is a DEM free from single-cell \"pits,\" which are most
often anomalies that can interfere with hydrologic modeling.

### Details {#details .heading3}

It is recommended to run **Fill Pits** before surface analysis is
performed with commands such as
**[Grade](grade-details.htm "Grade"){#h367577 .jumptemplate
target="_self"}**, **[Aspect](aspect-details.htm "Aspect"){#h367578
.jumptemplate target="_self"}**,
**[Profile](inflection_angle-details.htm "Inflection/Angle"){#h367579
.jumptemplate target="_self"}**,
**[Viewshed](viewshed-details.htm "Viewshed"){#h367580 .jumptemplate
target="_self"}**, **[Buffer](buffer-details.htm "Buffer"){#h367581
.jumptemplate target="_self"}**, and
**[Distance/Cost](distancecost-details.htm "Distance/Cost"){#h367582
.jumptemplate
target="_self"}**[,](distancecost-details.htm "Distance/Cost"){#h367582_2
.jumptemplate target="_self"} or hydrologic analysis is done with
commands such as **[Downhill
Path](downhillpath-details.htm "Downhill Path"){#h367583 .jumptemplate
target="_self"}** and **[Flow
Concentration](flowconcentration-details.htm "Flow Concentration"){#h367584
.jumptemplate target="_self"}**.

To fill depressions larger than a single cell, use the **[Fill
Depressions](filldepressions-details.htm "Fill Depressions"){#h367576
.jumptemplate target="_self"}** command.

The value of each cell of the input layer is compared with the values of
the eight adjacent cells. When the eight adjacent cells all have
non-VOID values, and when the value of the cell being considered is less
than the values of the surrounding cells, it is assigned the smallest
value of the eight adjacent cells. Otherwise, the value remains the
same.

Cells in the input layer with value VOID result in cells with the value
VOID in the output layer. The values of cells on the edges of the input
layer, regardless of the values of the surrounding cells, are carried
over to the output layer.

[Fill Pits Example](fillpits-example.htm "Fill Pits Example"){#h367895
.jumptemplate target="_self"}
