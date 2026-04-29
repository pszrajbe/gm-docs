##### Downhill Accumulation Example {#t367277 .heading5}

The grid layer below is the result of running the **[Downhill
Path](downhillpath-details.htm "Downhill Path"){#h367583 .jumptemplate
target="_self"}** command with the **Hydrological flow** option on a
depressionless Digital Elevation Model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}). Note that the cell values are restricted to cardinal
direction values. The legend text was added by hand in the [Edit
window](editwindow-details.htm "Edit"){#h367599 .jumptemplate
target="_self"}. This layer is suitable for use in hydrological
modeling.

![](o367881.png){#f367881 .hgdalloutputslinkedgeomediatemplate
height="257" width="500" vspace="0" hspace="0" align="bottom"
border="0"}

Running **Downhill Accumulation** on the **Downhill Path** grid layer
produces a **Result layer** in which each cell is assigned a value
indicating the number of cells directly uphill from that cell. The
default color sequence reveals the stream network. Examination with the
[Query Raster Values
tool](ControlsAndTools-Details.htm "Edit Window - Viewing Controls and Tools"){#h371602
.jumptemplate target="_self"} shows the accumulation values:

![](o367882.png){#f367882 .hgdalloutputslinkedgeomediatemplate
height="334" width="380" vspace="0" hspace="0" align="bottom"
border="0"}

To convert the flow accumulation values to drainage area values, use the
[Calculator](calculator-details.htm "Calculator"){#h367433 .jumptemplate
target="_self"} to multiply the results by the square of the cell
resolution.

Flow accumulation information is useful for identifying the location of
a drainage network. Use the
**[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command to extract the drainage network from the
**Downhill Accumulation** result. Recode all values above a minimum
accumulation to \"1\" (the value required by the
**[Segmentation](segmentation-details.htm "Segmentation"){#h367763
.jumptemplate target="_self"}** command to segment a stream network).

![](o367883.png){#f367883 .hgdalloutputslinkedgeomediatemplate
height="323" width="380" vspace="0" hspace="0" align="bottom"
border="0"}

[Downhill
Accumulation](downhillaccumulation-details.htm "Downhill Accumulation"){#h367758
.jumptemplate target="_self"}

[Downhill Accumulation
Troubleshooting](downhillaccumulation-errors.htm "Downhill Accumulation Troubleshooting"){#h367880
.jumptemplate target="_self"}
