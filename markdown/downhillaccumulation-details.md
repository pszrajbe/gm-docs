#### Downhill Accumulation {#t367275 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Downhill Accumulation.**

The **Downhill Accumulation** command is part of a suite of operations
used for hydrological analysis. Using as input a flow direction layer,
it produces a grid layer of flow accumulation values.

### Inputs {#inputs .heading3}

Downhill Accumulation requires as **Source layer** a [flow
direction](downhillpath-details.htm "Downhill Path"){#h367583
.jumptemplate target="_self"} grid layer of cardinal flow direction
values, such as that produced by the **Hydrologic flow** option of the
**[Downhill Path](downhillpath-details.htm "Downhill Path"){#h367583_2
.jumptemplate target="_self"}** command. Cells in the flow direction
grid layer with a value of \"0\" are considered stream outlets or sinks.

A flow direction grid layer encoded with *non*-cardinal direction values
cannot be used with the **Downhill Accumulation** command.

### Results {#results .heading3}

The **Downhill Accumulation** command produces a **Result layer** with
data values that give, for each cell, the total number of cells on a
direct uphill path from that cell. In other words, the data value for
each cell gives the number of cells from which runoff would drain to
that cell.

### Details {#details .heading3}

The upstream drainage area for a given cell can be calculated by
multiplying the cell data value (that is, the number of uphill cells) by
the cell area.

[Downhill Accumulation
Example](downhillaccumulation-example.htm "Downhill Accumulation Example"){#h367879
.jumptemplate target="_self"}

[Downhill Accumulation
Troubleshooting](downhillaccumulation-errors.htm "Downhill Accumulation Troubleshooting"){#h367880
.jumptemplate target="_self"}
