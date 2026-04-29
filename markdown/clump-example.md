##### Clump Example {#t367068 .heading5}

### Using Clump to Assign Unique Values to Polygons {#using-clump-to-assign-unique-values-to-polygons .heading3}

In thematic grid layers, a unique value is assigned to each theme. For
example, in a land cover layer, forests may be assigned the value \"1\",
swamps \"2\", and grassland \"3\".

The **[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command has been used on the following land cover
layer to extract the cells representing forests, producing a layer in
which forest cells are assigned a single value and other cells are
assigned the value \"VOID\".

![](o367471.png){#f367471 .hgdalloutputslinkedgeomediatemplate
height="238" width="414" vspace="0" hspace="0" align="bottom"
border="0"}

**Clump** assigns a unique value to each polygon of cells that
represents a forest stand. To include cells that are diagonally adjacent
(in contact at their corners) in the same groups, specify a **Maximum
Distance** equal to or greater than the distance between their centers.
In this case, a **Maximum Distance** of one cell is specified.

![](o367472.png){#f367472 .hgdalloutputslinkedgeomediatemplate
height="237" width="426" vspace="0" hspace="0" align="bottom"
border="0"}

This **Result layer** may be used for further data extraction.

[Clump](clump-details.htm "Clump"){#h367474 .jumptemplate
target="_self"}

[Clump
Troubleshooting](clump-errors.htm "Clump Troubleshooting"){#h367475
.jumptemplate target="_self"}

#####  {#section .heading5}

####  {#section-1 .heading4}
