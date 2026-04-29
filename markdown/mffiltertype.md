##### MFFilterType Enumeration (Keigan Grid) {#t382051 .heading5}

The
[FilterType](filtertype.htm "FilterType Property (MFFilter - Keigan Grid)"){#h385173
.jumptemplate target="_self"} property of the
[MFFilter](mffilter.htm "MFFilter Object (Keigan Grid)"){#h384920
.jumptemplate target="_self"} object is of type MFFilterType. The
enumeration specifies an image processing filtering algorithm.

*mfChavez*

Specifies the Chavez filter. This filter emphasizes high frequency
features and filters out low frequency changes in data values. It
enhances fine detail, edges, and linear features. However, details in
flat areas are lost and noise can be emphasized. This filter should be
used after the data has been filtered to remove noise.

The Chavez filter uses the following equation:

![](385179.gif){#f385179 .embeddedgiffiletemplate height="224"
width="365" vspace="0" hspace="0" align="bottom" border="0"}

A custom kernel can be defined with the
[KernelMap](kernelmap.htm "KernelMap Property (MFFilter - Keigan Grid)"){#h385175
.jumptemplate target="_self"} property of the
[MFFilter](mffilter.htm "MFFilter Object (Keigan Grid)"){#h384920_2
.jumptemplate target="_self"} object.

For a kernel that is m cells by m cells in size, the filter cannot be
applied to a border of (m - 1)/2 cells around the map; these cells will
be assigned the value [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}. When the default kernel is
used, the output map will have a one-cell border with value Void.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfDiagonalDiff*

Specifies the Diagonal Difference filter. This filter is a
unidirectional edge detection filter. In remote sensing imagery, it
emphasizes surface roughness and linear features with diagonal trends.
When applied to a DEM, it creates a pseudo-shaded relief map.

The new data value of each cell is derived by comparing the original
data value with that of the cell diagonally to the right and below. The
data value of a cell with row/column coordinates (r,c) is compared with
that of the cell with row/column coordinates (r+1, c+1). If the data
values are the same, the new data value is 0. If the first value is
greater, the new data value will be 1. If the first value is smaller,
the new data value will be -1.

The filter cannot be applied to the last row and column of the map;
these cells will be assigned the value Void.

The Diagonal Difference filter does not use a kernel; if one is
specified, an error will result.

*mfHorizontalDiff*

Specifies the Horizontal Difference filter. This filter is a
unidirectional edge detection filter. In remote sensing imagery, it
emphasizes surface roughness and linear features with horizontal trends.
When applied to a DEM, it creates a pseudo-shaded relief map.

The new data value of each cell is derived by comparing the original
data value with that of the cell below it. The data value of a cell with
row/column coordinates (r,c) is compared with that of the cell with
row/column coordinates (r+1, c). If the data values are the same, the
new data value is 0. If the first value is greater, the new data value
will be 1. If the first value is smaller, the new data value will be -1.

The filter cannot be applied to the last row of the map; these cells
will be assigned the value Void.

The Horizontal Difference filter does not use a kernel; if one is
specified, an error will result.

*mfLaplacian1*

Specifies the Laplacian Type 1 filter. This filter emphasizes high
frequency features and filters out low frequency changes in data values.
It enhances fine detail, edges, and linear features, however details in
flat areas are lost and noise can be emphasized. This filter should be
used after the data has been filtered to remove noise.

The Laplacian Type 1 filter uses the following equation:

![](385180.gif){#f385180 .embeddedgiffiletemplate height="224"
width="365" vspace="0" hspace="0" align="bottom" border="0"}

A custom kernel can be defined with the
[KernelMap](kernelmap.htm "KernelMap Property (MFFilter - Keigan Grid)"){#h385175_2
.jumptemplate target="_self"} property of the
[MFFilter](mffilter.htm "MFFilter Object (Keigan Grid)"){#h384920_3
.jumptemplate target="_self"} object.

For a kernel that is m cells by m cells in size, the filter cannot be
applied to a border of (m - 1)/2 cells around the map; these cells will
be assigned the value Void. When the default kernel is used, the output
map will have a one-cell border with value \"Void.\"

*mfLaplacian2*

Specifies the Laplacian Type 2 filter. This filter emphasizes high
frequency features and filters out low frequency changes in data values.
It enhances fine detail, edges, and linear features, however details in
flat areas are lost and noise can be emphasized. This filter should be
used after the data has been filtered to remove noise.

The Laplacian Type 2 filter uses the following equation:

![](385181.gif){#f385181 .embeddedgiffiletemplate height="224"
width="365" vspace="0" hspace="0" align="bottom" border="0"}

A custom kernel can be defined with the
[KernelMap](kernelmap.htm "KernelMap Property (MFFilter - Keigan Grid)"){#h385175_3
.jumptemplate target="_self"} property of the
[MFFilter](mffilter.htm "MFFilter Object (Keigan Grid)"){#h384920_4
.jumptemplate target="_self"} object.

For a kernel that is m cells by m cells in size, the filter cannot be
applied to a border of (m - 1)/2 cells around the map; these cells will
be assigned the value Void. When the default kernel is used, the output
map will have a one-cell border with value Void.

*mfLowPass*

Specifies the Low Pass filter. This filter emphasizes low frequency
features and suppresses high frequency changes in data values. It can be
use to smooth or despeckle images.

The Low Pass filter uses the following equation:

![](385182.gif){#f385182 .embeddedgiffiletemplate height="224"
width="365" vspace="0" hspace="0" align="bottom" border="0"}

Custom kernel can be defined with the
[KernelMap](kernelmap.htm "KernelMap Property (MFFilter - Keigan Grid)"){#h385175_4
.jumptemplate target="_self"} property of the
[MFFilter](mffilter.htm "MFFilter Object (Keigan Grid)"){#h384920_5
.jumptemplate target="_self"} object.

For a kernel that is m cells by m cells in size, the filter cannot be
applied to a border of (m - 1)/2 cells around the map; these cells will
be assigned the value Void. When the default kernel is used, the output
map will have a one-cell border with value Void.

*mfSobel*

Specifies the Sobel filter. The Sobel filter is used for edge detection;
it exaggerates noise in remote sensing images and should, if possible,
be used after processing to reduce noise.

![](385183.gif){#f385183 .embeddedgiffiletemplate height="260"
width="277" vspace="0" hspace="0" align="bottom" border="0"}

The filter cannot be applied to a one-cell border around the map; these
cells will be assigned the value Void.

*mfVerticalDiff*

Specifies the Vertical Difference filter. This filter is a
unidirectional edge detection filter. In remote sensing imagery, it
emphasizes surface roughness and linear features with vertical trends.
When applied to a DEM, it creates a pseudo-shaded relief map.

The new data value of each cell is derived by comparing the original
data value with that of the cell directly below it. The data value of a
cell with row/column coordinates (r,c) is compared with that of the cell
with row/column coordinates (r+1, c). If the data values are the same,
the new data value is 0. If the first value is greater, the new data
value will be 1. If the first value is smaller, the new data value will
be -1.

The filter cannot be applied to the last column of the map; these cells
will be assigned the value Void.

The Vertical Difference filter does not use a kernel; if one is
specified, an error will result.

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
