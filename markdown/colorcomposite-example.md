##### Color Composite Example {#t367361 .heading5}

The **Color Composite** command is typically used to create color
composite images for visualization purposes. It can also be used in
conjunction with the
**[Supervised](supervised-details.htm "Supervised"){#h367511
.jumptemplate target="_self"}** command as an aid for creating training
areas.

### Creating a False Color Composite from TM Data {#creating-a-false-color-composite-from-tm-data .heading3}

Landsat Thematic Mapper remote sensing imagery is supplied in raw format
as seven separate files. In this example, the mid-infrared,
near-infrared, and red bands are used, as they typically produce a
well-contrasted false color composite image. Settings are selected for
each channel to create a **Result layer** of maximum contrast.

The mid-infrared band (Band 5) is assigned to the Red channel, with an
**Offset** value of -40 to reduce brightness, and a **Weight** value of
150% to increase contrast.

The near-infrared band (Band 4) is assigned to the Green channel, with
an **Offset** value of 20, to increase brightness, and a **Weight**
value of 90% to decrease contrast.

The red band (Band 3) is assigned to the Blue channel, with an
**Offset** value of -20, to reduce brightness, and a **Weight** value of
200% to increase contrast.

![](o368189.png){#f368189 .hgdalloutputslinkedgeomediatemplate
height="299" width="520" vspace="0" hspace="0" align="bottom"
border="0"}

The result is a false color composite image that can be used for feature
identification.

[Color Composite](colorcomposite-details.htm "Color Composite"){#h368188
.jumptemplate target="_self"}

[Color Composite
Troubleshooting](colorcomposite-errors.htm "Color Composite Troubleshooting"){#h368187
.jumptemplate target="_self"}
