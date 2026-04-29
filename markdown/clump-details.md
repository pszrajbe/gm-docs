#### Clump {#t367066 .heading4}

On the** Grid** tab, in the **Analysis** panel, click **Classification
\>** **Clump.**

The **Clump** command identifies \"clumps\" of cells that have the same
value and that are geographically connected. Two same-value cells are
considered \"geographically connected\" when they are within a
user-specified distance of each other.

Use the **Clump** command to assign unique identifying values to polygon
features, or to identify patterns of groupings of fragmented features.

### Inputs {#inputs .heading3}

**Clump** is commonly applied to thematic layers of univalued,
fragmented data points or areas, or univalued, contiguous polygons. The
command ignores cells with the value \"VOID\".

### Results {#results .heading3}

In the **Result layer**, each clump of cells is a map zone, having a
unique value.

### Details {#details .heading3}

The **Maximum distance** parameter specifies the maximum distance two
same-valued cells can be from each other, and still belong to the same
clump.

To calculate the distance between diagonally adjacent cells, **Clump**
uses the Pythagorean theorem:

![](o367467.png){#f367467 .hgdalloutputslinkedgeomediatemplate
height="151" width="250" vspace="0" hspace="0" align="bottom"
border="0"}    ![](o367468.png){#f367468
.hgdalloutputslinkedgeomediatemplate height="156" width="240" vspace="0"
hspace="0" align="bottom" border="0"}

[Clump Example](clump-example.htm "Clump Example"){#h367469
.jumptemplate target="_self"}

[Clump
Troubleshooting](clump-errors.htm "Clump Troubleshooting"){#h367475
.jumptemplate target="_self"}
