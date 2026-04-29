##### Thiessen Example {#t367091 .heading5}

#### Using Thiessen to Define Catchment Areas {#using-thiessen-to-define-catchment-areas .heading4}

The boundaries between the data points in a Thiessen/Voronoi polygon
define the catchment areas for each point. In the grid layer below, the
original data points represent the locations of convenience stores. In
this example, each data point has been assigned a unique value.

![](o367514.png){#f367514 .hgdalloutputslinkedgeomediatemplate
height="253" width="345" vspace="0" hspace="0" align="bottom"
border="0"}

The **Thiessen** command produces a **Result layer** representing the
catchment areas surrounding each convenience store. Thiessen
\"catchments\" contain all points that are closer to their center than
to any other center.

![](o367515.png){#f367515 .hgdalloutputslinkedgeomediatemplate
height="253" width="344" vspace="0" hspace="0" align="bottom"
border="0"}

#### Using Thiessen to Produce Catchment Area Boundaries {#using-thiessen-to-produce-catchment-area-boundaries .heading4}

If the **Thiessen polygon boundaries only** option is selected, the
**Result layer** will consist of VOID cells, and catchment area
boundaries denoted by lines of cells with the value of \"1\". This
**Result layer** was produced using the \"Stores\" **Source layer**
above.

![](o367516.png){#f367516 .hgdalloutputslinkedgeomediatemplate
height="196" width="223" vspace="0" hspace="0" align="bottom"
border="0"}

[Thiessen](thiessen-details.htm "Thiessen"){#h367457 .jumptemplate
target="_self"}
