##### Point Collision Detection {#t367182 .heading5}

Point collision detection allows users to rasterize point based queries
effectively (i.e. without any loss of data). For example, the graphic
presented below represents a point based query (called Boreholes) where
the average distance between all of the points is approximately 18
meters (i.e. some points are within 7 meters of one another, while
others are 50 meters or greater apart from one another).

![](o367695.png){#f367695 .hgdalloutputslinkedgeomediatemplate
height="322" width="465" vspace="0" hspace="0" align="bottom"
border="0"}

If this point based query is rasterized into a Study Area using the
**Rasterize Legend Entries** command, where the cell resolution of the
target Study Area is equal to 5 meters, then there is no problem with
multiple points landing in a single cell (i.e. no point collision will
occur, as each point easily falls within a unique cell and therefore
point collision options are not required to maintain data integrity).

![](o367696.png){#f367696 .hgdalloutputslinkedgeomediatemplate
height="318" width="459" vspace="0" hspace="0" align="bottom"
border="0"}

However, should this same query be rasterized into the a target Study
Area where the cell resolution is equal to 20 meters, then there will be
a problem with multiple points landing in a single cell.

![](o367697.png){#f367697 .hgdalloutputslinkedgeomediatemplate
height="316" width="459" vspace="0" hspace="0" align="bottom"
border="0"}

In the example provided below, the highlighted cell contains three
points.

![](o367698.png){#f367698 .hgdalloutputslinkedgeomediatemplate
height="317" width="459" vspace="0" hspace="0" align="bottom"
border="0"}

If the value of these three points is 4, 6, and 8 respectively, the
Replace option will encode the cell with a value equal 8 (or the last
value in the list). However, should the user choose the Mean (Average)
collision detection option, the resulting cell value in this instance
will equal 6 or (i.e. 4+6+8/3).

### Enabling Point Collision {#enabling-point-collision .heading3}

Point Collision options will be presented in the Available Attributes
dialog when a Point based query has been selected.

![](o367699.png){#f367699 .hgdalloutputslinkedgeomediatemplate
height="315" width="328" vspace="0" hspace="0" align="bottom"
border="0"}

The Point Collision drop-down list contains the following options:

- [Replace](replace.htm "Replace"){#h367700 .jumptemplate
  target="_self"}
- [Mean](mean.htm "Mean"){#h367701 .jumptemplate target="_self"}
- [Median](median.htm "Median"){#h367702 .jumptemplate target="_self"}
- [Mode](mode.htm "Mode"){#h367703 .jumptemplate target="_self"}
- [Add](add.htm "Add"){#h367704 .jumptemplate target="_self"}
- [Minimum](minimum.htm "Minimum"){#h367705 .jumptemplate
  target="_self"}
- [Maximum](maximum.htm "Maximum"){#h367706 .jumptemplate
  target="_self"}
- [First](first.htm "First"){#h367707 .jumptemplate target="_self"}
- [Last](last.htm "Last"){#h367708 .jumptemplate target="_self"}
