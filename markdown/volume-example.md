##### Volume Example {#t367324 .heading5}

### Using Volume to determine the volume of a single cell pit. {#using-volume-to-determine-the-volume-of-a-single-cell-pit. .heading3}

The map on the left, below, is a **Cartographic plane** map of the Study
Area. The cell resolution is 10m (i.e., each cell is 10m x 10m). The
Cartographic plane map has a uniform elevation of 10m above a datum
(e.g., mean sea level). The map in the center is a Digital Elevation
Model (DEM) of the Study Area. This map also has a uniform elevation of
10m above the same datum as the Cartographic plane map with the
exception of the center cell which has an elevation of 0m. This implies
that in this cell there is a pit that is 10m x 10m in horizontal
dimensions by 10m deep.

![](o368034.png){#f368034 .hgdalloutputslinkedgeomediatemplate
height="353" width="707" vspace="0" hspace="0" align="bottom"
border="0"}

If the Cartographic plane map were overlain on the DEM and a volume
calculation made based upon the difference in elevation between the two
layers, the center cell would have a volume of 1000 cubic metres. All
other cells would have a volume of 0 cubic metres. This model does not
reflect how this 10m deep hole would likely appear in the real world. It
is rare on natural surfaces for holes to be perfect cubes. It is more
likely that this hole would have sloping sides extending from the
neighboring cells to a point that is 10m below its neighbors.

The Incremental Volume algorithm attempts to address this discrepancy
between the Grid data structure and surficial structures in nature by
reshaping the one cell pit so that it has sloping sides that extend into
the neighbouring cells. The Incremental Volume algorithm still returns a
total volume of 1000 cubic metres for this hole, but that volume is
divided up among the center cell and its eight surrounding neighbours,
modelling an inverted pyramid (refer to the result map on the right
above). The center cell is assigned a value of -583.333 cubic metres
(583.333 cubic metres below the cartographic plane). The surrounding
cells are assigned a total volume of 416.667cubic metres. The cells
surrounding the pit are assigned a volume of 0 cubic metres because they
fall at the same elevation as the cartographic plane. The cells around
the outside edge of the map are assigned a value VOID as this command
does not perform interpolation along the edges.

### Using Volume to determine the volume of a single cell pile. {#using-volume-to-determine-the-volume-of-a-single-cell-pile. .heading3}

The map on the left, below, is a **Cartographic plane** map of the Study
Area. The cell resolution is 10m (i.e., each cell is 10m x 10m). The
Cartographic plane map has a uniform elevation of 0m above a datum
(e.g., mean sea level). The map in the center is a Digital Elevation
Model (DEM) of the Study Area. This map also has a uniform elevation of
0m above the same datum as the Cartographic plane map with the exception
of the center cell which has an elevation of 10m. This implies that in
this cell there is a pile that is 10m x 10m in horizontal dimensions by
10m high.

![](o368035.png){#f368035 .hgdalloutputslinkedgeomediatemplate
height="350" width="707" vspace="0" hspace="0" align="bottom"
border="0"}

If the Cartographic plane map were overlain on the DEM and a volume
calculation made based upon the difference in elevation between the two
layers, the center cell would have a volume of 1000 cubic metres. All
other cells would have a volume of 0 cubic metres. This model does not
reflect how this 10m high pile would likely appear in the real world. It
is rare on natural surfaces for peaks to be perfect cubes. It is more
likely that this pile would have sloping sides extending from the
neighbouring cells to a point that is 10m above its neighbours.

The Incremental Volume algorithm attempts to address this discrepancy
between the Grid data structure and surficial structures in nature by
reshaping the one cell pile so that it has sloping sides that extend
into the neighbouring cells. The Incremental Volume algorithm still
returns a total volume of 1000 cubic metres for this pile, but that
volume is divided up among the center cell and its eight surrounding
neighbours, modelling a pyramid (refer to the result map on the right
above). The center cell is assigned a value of 583.333 cubic metres
(583.333 cubic metres above the cartographic plane). The surrounding
cells are assigned a total volume of 416.667cubic metres. The cells
surrounding the pile are assigned a volume of 0 cubic metres because
they fall at the same elevation as the cartographic plane. The cells
around the outside edge of the map are assigned a value VOID as this
command does not perform interpolation along the edges.

### Using Volume to determine the volume of a landfill. {#using-volume-to-determine-the-volume-of-a-landfill. .heading3}

One important use for the **Volume** command is to perform cut and fill
analysis. For example, an old valley in the hillside in the map below
was filled in with hazardous waste in the 1940\'s. The waste was then
buried with soil. In recent times, hazardous chemicals turned up in the
local water supply so Federal officials decided to excavate the site and
clean and dispose of the fill.

Two surface models are created. First a Digital Elevation Model is made
from airborne LiDAR. This map will act as the **Surface layer**.

![](o368036.png){#f368036 .hgdalloutputslinkedgeomediatemplate
height="292" width="224" vspace="0" hspace="0" align="bottom"
border="0"}

A second DEM is interpolated from a contour map that predates the
infilling of the valley. This map will act as the **Source layer**.

![](o368037.png){#f368037 .hgdalloutputslinkedgeomediatemplate
height="293" width="224" vspace="0" hspace="0" align="bottom"
border="0"}

The **Calculator** is used to create a binary map of fill versus
non-fill. This map will act as the **Area** layer for a total volume
calculation.

![](o368038.png){#f368038 .hgdalloutputslinkedgeomediatemplate
height="293" width="225" vspace="0" hspace="0" align="bottom"
border="0"}

The **Volume** command is used to determine the Incremental Volume
difference between these two DEMs. The Area polygon(s) of the **Area
layer** is then used to total the Incremental Volume for all cells that
fall within each polygon of the area layer.

![](o368039.png){#f368039 .hgdalloutputslinkedgeomediatemplate
height="296" width="226" vspace="0" hspace="0" align="bottom"
border="0"}

[Volume](volume-details.htm "Volume"){#h368040 .jumptemplate
target="_self"}
