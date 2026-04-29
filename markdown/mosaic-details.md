#### Mosaic {#t367175 .heading4}

On the **Grid** tab, in the **Layer** panel, click **Mosaic.**

Many grid data sets, such as United States Geological Survey (USGS)
spatial data transfer standard (SDTS) Digital Elevation Models
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}s) and digital terrain elevation data (DTED) files, are
distributed as tiles. Commonly, multiple tiles are required to encompass
the entire area of interest in a [Study
Area](glossary.htm#o369008 "Study Area"){#h370776 .jumptemplate
target="_self"}. When multiple layers are imported, the Study Area
extent is defined by the combined extents of the layers.

The **Mosaic** command layers tiles in a Study Area to make a single
layer containing all the data of the individual tiles. This is useful
when analyzing an entire area of interest rather than individual tiles.
Use **[Delete](delete-details.htm "Delete"){#h367612 .jumptemplate
target="_self"}** to remove the original tiles from disk when they are
no longer required.

Choose the layers from the **Grid layers available** list and move them
to the **Grid layers to mosaic** list. Once all the layers of the mosaic
have been selected, click **OK** to generate the mosaic layer.

If an attribute is specified for one or more of the input grid layers,
then all color information will be lost and a default color scheme of
black to white will be applied to the output grid layer. Use the
[Edit](editwindow-details.htm "Edit"){#h367599 .jumptemplate
target="_self"} command to apply colors to the zones.

[Mosaic
Troubleshooting](mosaic-errors.htm "Mosaic Troubleshooting"){#h367687
.jumptemplate target="_self"}
