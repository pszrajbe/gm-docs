##### Detect Edges Example {#t367385 .heading5}

### Using Detect Edges to Enhance Satellite Images and Detect Edges {#using-detect-edges-to-enhance-satellite-images-and-detect-edges .heading3}

Satellite images contain boundaries between surfaces with different
frequency responses. Boundaries can exist between crop types,
urban-rural areas, vegetation, soil types, or rock types. Boundaries, or
edges, are rapid changes in values across a small area and thus are
termed localized features. They are usually linear.

In the example below, a segment of a
[SPOT](glossary.htm#o369006 "SPOT"){#h372097 .jumptemplate
target="_self"} (Système pour l\'Observation de la Terre) 10 meter
resolution satellite image of a rural-urban fringe is used as the
**Source layer**. The band XS2+P represents data collected in the 0.61
to 0.68 micron range of the electromagnetic spectrum. These wavelengths
cover most of the red light part of the spectrum.

![](o368238.png){#f368238 .hgdalloutputslinkedgeomediatemplate
height="299" width="289" vspace="0" hspace="0" align="bottom"
border="0"}

Red wavelength imagery is useful for discerning urban features such as
roads, buildings, and parking lots. Green and near infrared imagery is
useful for discerning vegetation, soil, and crops.

When the following filters are applied, local variation, areas of rapid
change, and edges are all enhanced.

### Chavez {#chavez .heading3}

The **Chavez** filter is a low-level image enhancement that sharpens
features, producing the following results on the red wavelength SPOT
image:

![](o368239.png){#f368239 .hgdalloutputslinkedgeomediatemplate
height="299" width="285" vspace="0" hspace="0" align="bottom"
border="0"}

The farm fields, buildings, roads, and vegetated areas are better
defined than in the original **Source layer**. This image can be further
enhanced by using the **Change in zone area** distribution from the
Legend Window\'s [Color
Sequence](colorsequence-details.htm "Applying Color Sequences"){#h367654
.jumptemplate target="_self"} dialog box for the color sequence. In
particular, the boundary between the commercial/industrial areas and the
suburban areas is much more distinct:

![](o368240.png){#f368240 .hgdalloutputslinkedgeomediatemplate
height="305" width="290" vspace="0" hspace="0" align="bottom"
border="0"}

This image is suitable for use as a base map or for visual land-use
classification.

### Laplacian1 {#laplacian1 .heading3}

The **Laplacian1** filter is a medium-level image enhancement that
sharpens features and produces the following results on the red
wavelength SPOT image:

![](o368241.png){#f368241 .hgdalloutputslinkedgeomediatemplate
height="302" width="289" vspace="0" hspace="0" align="bottom"
border="0"}

Overall, this image appears flatter than the original, but linear
features and buildings appear sharply outlined. This image can be
further enhanced by using the **Change in zone area** distribution from
the Legend Window\'s [Color
Sequence](colorsequence-details.htm "Applying Color Sequences"){#h367654_2
.jumptemplate target="_self"} dialog box for the color sequence. The
roads, buildings, and fields have very distinct outlines and are easily
distinguished:

![](o368242.png){#f368242 .hgdalloutputslinkedgeomediatemplate
height="300" width="285" vspace="0" hspace="0" align="bottom"
border="0"}

This image is suitable for use as a base map or for visual land-use
classification. **Detect Edges** changes the values of the **Source
layer**, making it invalid for automated classification algorithms. To
use satellite imagery for band ratioing or other automatic
classification, use the unfiltered **Source layer**.

### Laplacian2 Filter {#laplacian2-filter .heading3}

The **Laplacian2** filter is a medium-level image enhancement that
sharpens features and produces the following results on the red
wavelength SPOT image:

![](o368243.png){#f368243 .hgdalloutputslinkedgeomediatemplate
height="297" width="282" vspace="0" hspace="0" align="bottom"
border="0"}

Overall, this image appears flatter than the original, but linear
features and buildings appear sharply outlined. This image can be
further enhanced by using the **Change in zone area** distribution from
the Legend Window\'s [Color
Sequence](colorsequence-details.htm "Applying Color Sequences"){#h367654_3
.jumptemplate target="_self"} dialog box for the color sequence. The
roads, buildings, and fields have very distinct outlines and are easily
distinguished:

![](o368244.png){#f368244 .hgdalloutputslinkedgeomediatemplate
height="300" width="285" vspace="0" hspace="0" align="bottom"
border="0"}

This image is suitable for use as a base map or for visual land-use
classification. **Detect Edges** changes the values of the **Source
layer**, making it invalid for automated classification algorithms. To
use satellite imagery for band ratioing or other automatic
classification, use the unfiltered **Source layer**.

### Sobel {#sobel .heading3}

The **Sobel** filter is a high-level edge enhancement filter that
outlines features along boundaries and produces the following results on
the red wavelength SPOT image:

![](o368245.png){#f368245 .hgdalloutputslinkedgeomediatemplate
height="299" width="285" vspace="0" hspace="0" align="bottom"
border="0"}

The farm fields, roads, and urban features have all been sharply
outlined by bright coloring; their interiors are dark. This image can be
further enhanced by using the **Change in zone area** distribution from
the Legend Window\'s [Color
Sequence](colorsequence-details.htm "Applying Color Sequences"){#h367654_4
.jumptemplate target="_self"} dialog box for the color sequence. The
edges of fields, roads, and buildings are easily distinguished:

![](o368246.png){#f368246 .hgdalloutputslinkedgeomediatemplate
height="302" width="290" vspace="0" hspace="0" align="bottom"
border="0"}

This image is suitable for use as a base map or for visual land-use
classification. **Detect Edges** changes the values of the **Source
layer**, making it invalid for automated classification algorithms. To
use satellite imagery for band ratioing or other automatic
classification, use the unfiltered **Source layer**.

[Detect Edges](detectedges-details.htm "Detect Edges"){#h367598
.jumptemplate target="_self"}

[Detect Edges
Troubleshooting](detectedges-errors.htm "Detect Edges Troubleshooting"){#h368237
.jumptemplate target="_self"}

####  {#section .heading4}
