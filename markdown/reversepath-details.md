#### Reverse Path {#t367306 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Reverse Path.**

The **Reverse Path** command takes as input a path direction grid layer,
and produces a layer of reversed path directions.

### Inputs {#inputs .heading3}

**Reverse Path** takes a **Source layer** of network path directions,
such as those produced by the **[Downhill
Path](downhillpath-details.htm "Downhill Path"){#h367583 .jumptemplate
target="_self"}**,
**[Distance/Cost](distancecost-details.htm "Distance/Cost"){#h367582
.jumptemplate target="_self"}**, and
**[Buffer](buffer-details.htm "Buffer"){#h367581 .jumptemplate
target="_self"}** commands.

### Results {#results .heading3}

For certain applications, it is necessary to move through a path network
in the reverse direction, for example, to follow a stream back to its
source. To move through the reversed path grid layer, use the
**Distance/Cost** command.

**Reverse Path** produces a **Result layer** of reversed network path
directions. Input cells that have only output flow are encoded in the
**Result layer** as \"0.\" Terminal cells in the **Source layer** become
source cells in the **Result layer**.

The neighborhood of each cell is examined to determine which adjacent
cells flow into the cell. The cell is then encoded with a value
indicating the reversed path direction. These values are based on powers
of two, where 1=E, 2=SE, 4=S, 8=SW, 16=W, 32=NW, 64=N, and 128=NE.

The directional scheme is additive. For example, for a cell representing
a segment of an east-west road, movement in both these directions is
permitted, but not any others. This road segment cell would be encoded
with the value 1+16=17.

![](o367981.png){#f367981 .hgdalloutputslinkedgeomediatemplate
height="118" width="114" vspace="0" hspace="0" align="bottom"
border="0"}

[Reverse Path
Example](reversepath-example.htm "Reverse Path Example"){#h367983
.jumptemplate target="_self"}
