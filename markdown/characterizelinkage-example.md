##### Characterize Linkage Example {#t367198 .heading5}

The **Characterize Linkage** command is used to encode cells in a linear
network layer, such as a road network, a river network, a pipeline, a
migration pathway network, boundary network, or other linear feature,
with descriptive values that indicate the inferred shape of a linear
condition.

The results of the **Characterize Linkage** command can also be used in
tandem with the **[Recode](recode-details.htm "Recode"){#h367473
.jumptemplate target="_self"}** command to locate network shapes such as
T-intersections, dead ends, or forks in the road.

### Using the Characterize Linkage Command to Locate Intersections within a Network Layer {#using-the-characterize-linkage-command-to-locate-intersections-within-a-network-layer .heading3}

In this example, **Characterize Linkage** is used to analyze all the
highways as one continuous network. To use this command, the cells in
the **Source layer** must have the same value throughout. If this is not
the case, use the **[Recode](recode-details.htm "Recode"){#h367473_2
.jumptemplate target="_self"}** command to create the univalued **Source
layer**.

![](o367728.png){#f367728 .hgdalloutputslinkedgeomediatemplate
height="323" width="440" vspace="0" hspace="0" align="bottom"
border="0"}

In the example above, the entire network has been encoded with the
value 1. Use **Characterize Linkage** to encode the cells in the
**Source layer** with descriptive values that indicate their inferred
shape or linear condition.

![](o367729.png){#f367729 .hgdalloutputslinkedgeomediatemplate
height="365" width="482" vspace="0" hspace="0" align="bottom"
border="0"}

The **Result layer** contains the original network of highways; however,
each cell that makes up the network has been encoded with a value
representing the inferred shape of the linear condition. In the example
above, the cell in the middle of the five-cell by five-cell matrix has
the value 45, which represents a right-angle four-way intersection.

[Characterize
Linkage](characterizelinkage-details.htm "Characterize Linkage"){#h367710
.jumptemplate target="_self"}

####  {#section .heading4}
