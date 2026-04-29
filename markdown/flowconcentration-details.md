#### Flow Concentration {#t367289 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \> Flow
Concentration.**

The **Flow Concentration** command calculates the drainage path for
every cell in a surface grid layer (such as a Digital Elevation Model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"})) based both on the amount of initial run-off and any
cumulative amounts that pass through the cell.

### Inputs {#inputs .heading3}

The **Flow Concentration** command requires inputs that define run-off,
either as a **Source layer**, or as a global **Run-off value**, and a
**Surface layer**, which defines the terrain.

When a run-off **Source layer** is used, the value of each cell is the
initial run-off for that cell. Cells not receiving run-off have the
value \"0.\" There must be at least one cell with a positive run-off
value. Negative run-off values are not permitted and are therefore
ignored. The data units of the **Source layer** (if any) will be applied
to the **Result layer**.

When run-off is defined by the **Run-off value** parameter, the same
run-off value is applied uniformly over the entire area, and no data
units are assigned.

Typically, the **Surface layer** is a DEM. It is recommended, although
not necessary, that the **Surface layer** be converted to [floating
point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} values using the **Float** function in the
[Calculator](calculator-details.htm "Calculator"){#h367433 .jumptemplate
target="_self"}. This will improve the accuracy of the predictions and
reduce rounding errors.

### Results {#results .heading3}

**Flow Concentration** generates a **Result layer** with cell values
giving the cumulative flow that has passed through each cell during the
drain process. The algorithm assumes that all run-off will drain as
overland flow. It does not take into account infiltration, ponding,
storage by vegetation, or evaporation.

The type of the Result layer (either floating-point or fixed-point) will
be the same as the Source layer.

### Details {#details .heading3}

Use the **Flow Concentration** command to predict stream paths. The
elevation **Surface layer** controls the downhill path through each
cell. The downhill direction is the steepest slope out of the cell
(i.e., the greatest downhill elevation change leading out of the cell
into the eight adjacent cells). If two or more adjacent cells have the
same lowest value, then the flow is divided evenly among them. If none
of the adjacent cells is lower, then flow stops.

Do not use the **Flow Concentration** command to determine actual flows;
rather, use it to determine potential flows or define areas of flow
concentration.

It is a good practice to execute the **[Local
Scan](localscan-details.htm "Local Scan"){#h367603 .jumptemplate
target="_self"}** command with the **Average** option on a DEM before
using it as input to the **Flow Concentration** command. The **Local
Scan** **Average** command removes anomalous values and allows **Flow
Concentration** to better define the drainage network.

#### How the Flow Concentration Command Works {#how-the-flow-concentration-command-works .heading4}

Start either with an elevation **Surface layer** and a run-off **Source
layer**, or an elevation **Surface layer** and a **Run-off value**.

![](o367897.png){#f367897 .hgdalloutputslinkedgeomediatemplate
height="180" width="311" vspace="0" hspace="0" align="bottom"
border="0"}

### Step 1 {#step-1 .heading3}

Run-off in cell 0,0. The run-off does not flow out of this cell as there
is no adjacent cell with a lower elevation value (see the Elevation
**Surface layer** above):

![](o367898.png){#f367898 .hgdalloutputslinkedgeomediatemplate
height="108" width="108" vspace="0" hspace="0" align="bottom"
border="0"}

### Step 2 {#step-2 .heading3}

Run-off in cell 0,1. The run-off flows through 0,1 and accumulates in
0,0 because 0,0 is the lowest adjacent cell to 0,1:

![](o367899.png){#f367899 .hgdalloutputslinkedgeomediatemplate
height="108" width="108" vspace="0" hspace="0" align="bottom"
border="0"}

### Step 3 {#step-3 .heading3}

Run-off in cell 1,0. The run-off flows through 1,0 and accumulates in
0,0 because 0,0 is the lowest adjacent cell to 1,0:

![](o367900.png){#f367900 .hgdalloutputslinkedgeomediatemplate
height="108" width="108" vspace="0" hspace="0" align="bottom"
border="0"}

### Step 4 {#step-4 .heading3}

Run-off in cell 1,1. The run-off flows through 1,1 and accumulates in
0,0 because 0,0 is the lowest adjacent cell to 1,1:

![](o367901.png){#f367901 .hgdalloutputslinkedgeomediatemplate
height="108" width="108" vspace="0" hspace="0" align="bottom"
border="0"}

### Final Drainage Grid Layer {#final-drainage-grid-layer .heading3}

Each cell value in the final **Result layer** indicates how much run-off
has passed through that cell:

![](o367902.png){#f367902 .hgdalloutputslinkedgeomediatemplate
height="108" width="108" vspace="0" hspace="0" align="bottom"
border="0"}

[Flow Concentration
Example](flowconcentration-example.htm "Flow Concentration Example"){#h367903
.jumptemplate target="_self"}
