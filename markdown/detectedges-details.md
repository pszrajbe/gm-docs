#### Detect Edges {#t367383 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Zone \> Detect
Edges.**

The **Detect Edges** command is used to improve image quality, enhance
edges, and detect boundaries by emphasizing small-scale, abrupt changes
in continuous data.

**Detect Edges** offers seven filter options that use different
averaging and weighting schemes.

### Inputs {#inputs .heading3}

The **Source layer** typically is a continuous data set such as a
Digital Elevation Model ([DEM](glossary.htm#o368989 "DEM"){#h370984
.jumptemplate target="_self"}), satellite image or air photograph.

### Results {#results .heading3}

The **Result layer** will appear similar to the **Source layer.**
However, the **Result layer** values reflect the relationship of each
cell with its neighbors, making it appropriate for use as a base map or
for visual land-use classification.

The **Detect Edges** command changes the values of the **Source layer**,
making it invalid for automated classification algorithms. To use
satellite imagery for band ratioing or other automatic classification,
use the unfiltered **Source layer**.

## Filter Details {#filter-details .heading2}

#### Chavez {#chavez .heading4}

The **Chavez** filter uses a weighted average of the cells surrounding
the target cell to emphasize small-scale changes and filter out
large-scale changes. Each cell in the default kernel carries a weight of
one; these values can be adjusted by specifying a **Kernel layer**. The
values of the specified **Kernel layer** will be treated as multipliers
for the corresponding cell values.

![](o368229.png){#f368229 .hgdalloutputslinkedgeomediatemplate
height="76" width="81" vspace="0" hspace="0" align="bottom" border="0"}

The new cell value is calculated as two times the center value in the
window, minus the average of the weighted values in the window:

![](o368230.png){#f368230 .hgdalloutputslinkedgeomediatemplate
height="169" width="268" vspace="0" hspace="0" align="bottom"
border="0"}

#### Laplacian1 {#laplacian1 .heading4}

The **Laplacian1** filter uses the weighted sum of four cells
surrounding the target cell (directly above, below, and to each side) to
emphasize small-scale changes and filter out large-scale changes. Each
cell in the default kernel carries a weight as specified below; these
values can be adjusted by specifying a **Kernel layer**. The values of
the specified **Kernel layer** will be treated as multipliers for the
corresponding cell values.

![](o368231.png){#f368231 .hgdalloutputslinkedgeomediatemplate
height="111" width="86" vspace="0" hspace="0" align="bottom" border="0"}

The new cell value is calculated as the sum of all cell values
multiplied by the weights of the kernel:

![](o368232.png){#f368232 .hgdalloutputslinkedgeomediatemplate
height="106" width="268" vspace="0" hspace="0" align="bottom"
border="0"}

#### Laplacian2 {#laplacian2 .heading4}

The **Laplacian2** filter uses the weighted sum of the eight cells
surrounding the target cell to emphasize small-scale changes and filter
out large-scale changes. Each cell in the default kernel carries a
weight as specified below; these values can be adjusted by specifying a
**Kernel layer**. The values of the specified **Kernel layer** will be
treated as multipliers for the corresponding cell values.

![](o368233.png){#f368233 .hgdalloutputslinkedgeomediatemplate
height="111" width="86" vspace="0" hspace="0" align="bottom" border="0"}

The new cell value is calculated as the sum of all cell values
multiplied by the weights of the kernel:

![](o368232.png){#f368232_1 .hgdalloutputslinkedgeomediatemplate
height="106" width="268" vspace="0" hspace="0" align="bottom"
border="0"}

#### Sobel {#sobel .heading4}

The **Sobel** filter generates an image where sharp changes in data
values are greatly emphasized. The Sobel filter is based on gradient
discontinuity. The components of gradient (a
[vector](glossary.htm#o369012 "Vector"){#h371005 .jumptemplate
target="_self"}) measure how rapidly pixel values change with distance
in the x and y directions; therefore, the Sobel filter is directional:
it is sensitive to both horizontal and vertical edges.

A custom kernel map cannot be specified for this modifier. The Sobel
filter uses a three-cell by three-cell window:

![](o368234.png){#f368234 .hgdalloutputslinkedgeomediatemplate
height="104" width="83" vspace="0" hspace="0" align="bottom" border="0"}

Cell values are calculated using the following formulae:

![](o368235.png){#f368235 .hgdalloutputslinkedgeomediatemplate
height="89" width="253" vspace="0" hspace="0" align="bottom" border="0"}

#### Horizontal Difference {#horizontal-difference .heading4}

The **Horizontal difference** filter is a unidirectional edge detection
filter. Linear features with horizontal trends are highlighted. Values
are assigned based on the difference in value from one cell to the cell
directly below. If cell values are the same, then a value of "0" is
assigned. If there is a positive difference, a value of "1" is assigned.
If there is a negative difference, a value of "-1" is assigned.

If the **Horizontal difference** filter is applied to remote sensing
imagery, surface roughness is emphasized. When applied to
[DEM](glossary.htm#o368989 "DEM"){#h370984_2 .jumptemplate
target="_self"}s, a pseudo-shaded relief layer is created with lighting
either from the top or the bottom, depending on the color sequence
applied.

#### Vertical Difference {#vertical-difference .heading4}

The **Vertical difference** filter is a unidirectional edge detection
filter. Linear features with vertical trends are highlighted. Values are
assigned based on the difference in value from one cell to the cell
directly to the right. If cell values are the same, then a value of "0"
is assigned. If there is a positive difference, a value of "1" is
assigned. If there is a negative difference, a value of "-1" is
assigned.

If the **Vertical difference** filter is applied to remote sensing
imagery, surface roughness is emphasized. When applied to DEMs, a
pseudo-shaded relief layer is created with lighting either from the left
or the right, depending on the color sequence applied.

The optimal color scheme for layers generated by the Vertical Difference
filter is "-1" = 100% red, 100% green, 100% blue; "0" = 50% red, 50%
green, 50% blue; and "1" = 0% red, 0% green, 0% blue. If this color
sequence produces a "reverse" image to the eye (i.e., hollows appear to
be hills and hills appear to be hollows), then try reversing the color
sequence.

#### Diagonal Difference {#diagonal-difference .heading4}

The **Diagonal difference** filter is a unidirectional edge detection
filter. Linear features with diagonal trends are highlighted. Values are
assigned based on the difference in value from one cell to the cell
below and to the right. If these cell values are the same, then a value
of "0" is assigned. If there is a positive difference, a value of "1" is
assigned. If there is a negative difference, a value of "-1" is
assigned.

If the **Diagonal difference** filter is applied to remote sensing
imagery, surface roughness is emphasized. When applied to DEMs, a
pseudo-shaded relief layer is created with lighting either from the top
left or the bottom right, depending on the color sequence applied.

The optimal color scheme for layers generated by the **Diagonal
difference** filter is "-1" = 100% red, 100% green, 100% blue; "0" = 50%
red, 50% green, 50% blue; and "1" = 0% red, 0% green, 0% blue. If this
color sequence produces a "reverse" image to the eye (i.e., hollows
appear to be hills and hills appear to be hollows), then try reversing
the color sequence.

[Detect Edges
Example](detectedges-example.htm "Detect Edges Example"){#h368236
.jumptemplate target="_self"}

[Detect Edges
Troubleshooting](detectedges-errors.htm "Detect Edges Troubleshooting"){#h368237
.jumptemplate target="_self"}
