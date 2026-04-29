##### Segmentation Example {#t367213 .heading5}

The **Segmentation** command uses a stream network layer and a flow
direction layer. The stream network layer cells must have the value
\"1\"; each non-network cell must have the value VOID.

![](o367761.png){#f367761 .hgdalloutputslinkedgeomediatemplate
height="415" width="335" vspace="0" hspace="0" align="bottom"
border="0"}

The flow direction layer should contain only [cardinal direction
values](downhillpath-details.htm "Downhill Path"){#h367583 .jumptemplate
target="_self"}; it must not contain any cells encoded with multiple
flow directions.

The result of the **Segmentation** command is a network grid layer in
which each segment is assigned a unique value. The non-network cells
retain the value VOID.

![](o367762.png){#f367762 .hgdalloutputslinkedgeomediatemplate
height="402" width="430" vspace="0" hspace="0" align="bottom"
border="0"}

[Segmentation](segmentation-details.htm "Segmentation"){#h367763
.jumptemplate target="_self"}
