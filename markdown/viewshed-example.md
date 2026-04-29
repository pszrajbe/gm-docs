##### Viewshed Example {#t367321 .heading5}

Viewshed analysis is a fundamental technique in
[raster](glossary.htm#o368998 "Raster"){#h369017 .jumptemplate
target="_self"}-based GIS. It has many applications in resource
development and tourism. For example, resource extraction companies can
use viewshed analysis to limit their development to those areas that
cannot be viewed from highways or urban areas.

### Using Viewshed to Determine Visibility of an Area {#using-viewshed-to-determine-visibility-of-an-area .heading3}

A forestry company wishes to determine how much of a highway\'s viewshed
their proposed clear-cuts will affect. A **Source layer** is
constructed, showing the location of the highway.

![](o368022.png){#f368022 .hgdalloutputslinkedgeomediatemplate
height="283" width="250" vspace="0" hspace="0" align="bottom"
border="0"}

The company also obtains a DEM of the area from the United States
Geological Survey (USGS).

![](o368023.png){#f368023 .hgdalloutputslinkedgeomediatemplate
height="388" width="381" vspace="0" hspace="0" align="bottom"
border="0"}

**Viewshed** is executed on these layers using the command\'s default
values, producing a **Result layer** showing which cells are visible
from the highway. The red cells, with a value of \"-1\", are the
viewing-location cells, while the value of each surrounding cell
indicates the number of viewing-location cells that can \"see\" that
cell.

![](o368024.png){#f368024 .hgdalloutputslinkedgeomediatemplate
height="284" width="497" vspace="0" hspace="0" align="bottom"
border="0"}

(![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Layer colors have been enhanced,
and legend text added for clarity.)

A further step in the analysis uses the **[Explicit Cross
Tabulation](explicitcrosstabulation-details.htm "Explicit Cross Tabulation"){#h367480
.jumptemplate target="_self"}** command on the results of **Viewshed**.

The forestry company provides a grid layer indicating the locations of
their proposed clear-cuts.

![](o368025.png){#f368025 .hgdalloutputslinkedgeomediatemplate
height="284" width="500" vspace="0" hspace="0" align="bottom"
border="0"}

**Explicit Cross Tabulation** is used to cross-tabulate **Viewshed**\'s
**Result layer** with the \"Clear Cuts\" layer. A value of \"1\" is
assigned to all cells that have both the value \"1\" in \"Clear Cuts\"
and a value in the range \"1 to 122\" in \"Viewshed\".

![](o368026.png){#f368026 .hgdalloutputslinkedgeomediatemplate
height="284" width="534" vspace="0" hspace="0" align="bottom"
border="0"}

The **Result layer** above isolates the cells in \"Clear Cuts\" that are
visible from the highway.

### Using Viewshed to Determine Visual Impact of an Obstruction {#using-viewshed-to-determine-visual-impact-of-an-obstruction .heading3}

A consultant wishes to determine the visual impact of a tower from a
certain viewing location. A DEM of the area is used as the **Surface
layer** for the **Viewshed** command:

![](o368027.png){#f368027 .hgdalloutputslinkedgeomediatemplate
height="306" width="427" vspace="0" hspace="0" align="bottom"
border="0"}

The **Source layer** indicates the viewing location:

![](o368028.png){#f368028 .hgdalloutputslinkedgeomediatemplate
height="299" width="413" vspace="0" hspace="0" align="bottom"
border="0"}

The **Obstruction layer** shows the location of the tower, and is
encoded with its height:

![](o368029.png){#f368029 .hgdalloutputslinkedgeomediatemplate
height="316" width="410" vspace="0" hspace="0" align="bottom"
border="0"}

The **Result layer** produced by the **Viewshed** command indicates the
visual impact of the tower from the viewing location.

![](o368030.png){#f368030 .hgdalloutputslinkedgeomediatemplate
height="308" width="501" vspace="0" hspace="0" align="bottom"
border="0"}

[Viewshed](viewshed-details.htm "Viewshed"){#h367580 .jumptemplate
target="_self"}

[Viewshed
Troubleshooting](viewshed-errors.htm "Viewshed Troubleshooting"){#h368021
.jumptemplate target="_self"}
