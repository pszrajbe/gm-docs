##### Length Example {#t367210 .heading5}

The **Length** command can be used to determine the total length of
segments within a network or to determine the individual cell lengths
that make up a network.

### Using the Length Command to Measure Cell Lengths in a Network Layer {#using-the-length-command-to-measure-cell-lengths-in-a-network-layer .heading3}

The **Length** command can be used to determine the length of each cell
in a network - such as network of highways - over a surface. In this
instance, ensure that all the highways in the **Source layer** have been
encoded with the same value. This can be done using the
**[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command. Include a Digital Elevation Model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}) **Surface layer** to provide the elevation information
needed in the calculation.

Use the **Cell length** option to produce a **Result layer** in which
each cell in the highway network is encoded with a value that represents
its length.

![](o367755.png){#f367755 .hgdalloutputslinkedgeomediatemplate
height="298" width="470" vspace="0" hspace="0" align="bottom"
border="0"}

### Using the Length Command to Measure the Total Length of Highways Over a Surface {#using-the-length-command-to-measure-the-total-length-of-highways-over-a-surface .heading3}

The **Length** command can be used to determine the length of linear
features - such as highways - over a surface. In this instance, ensure
that each highway in the **Source layer** has a unique value so that the
total length for each highway feature can be calculated. Include a
Digital Elevation Model ([DEM](glossary.htm#o368989 "DEM"){#h370984_2
.jumptemplate target="_self"}) **Surface layer** to provide the
elevation information needed in the calculation.

Use the **Total length** option to produce a **Result layer** in which
each highway feature is encoded with a value that represents its total
length.

![](o367756.png){#f367756 .hgdalloutputslinkedgeomediatemplate
height="328" width="470" vspace="0" hspace="0" align="bottom"
border="0"}

[Length](length-details.htm "Length"){#h367757 .jumptemplate
target="_self"}

[Length
Troubleshooting](length-errors.htm "Length Troubleshooting"){#h367754
.jumptemplate target="_self"}

####  {#section .heading4}
