##### Import a TIFF File with a World File {#t367253 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

TIFF (Tag(ged) Image File Format) is a public domain raster image file
format with the extension *.tif*. World files (extension \".tfw\") are
text files that provide some geographic information. The world file must
have the same name as the TIFF file.  Grid Analysis detects the TIFF
content as image or elevation data, and assigns the proper colors (for
images) or elevation values (for elevations) to each cell.

If you wish to import a GeoTIFF, please see the
[GeoTIFF](importgeotif-details.htm "Import a GeoTIFF File"){#h367820
.jumptemplate target="_self"} document.

### Input {#input .heading3}

In the first screen of the **[Import
Wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}**, specify the file(s) to be imported. The
user will be prompted to specify whether the file being imported is a
**GeoTIFF** or a **TIFF with world file**. Select **TIFF with world
file** and click **OK**. The world file must be in the same location as
the TIFF file, and must have the same file name, with the extension
*.tfw.*

A **Coordinate System File** must be also specified. Browse to, and
select, the appropriate CSF. If importing multiple TIFF with world
files, they must all share the same CSF. If there are multiple TIFF
files with multiple geometries, import them as separate collections with
their own CSFs.

No additional user inputs are required to import a grid file in TIFF
(with world file) format.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The data units are not obtained
from the source data.  The user will need to assign them using the
**[Information](information-details.htm "Layer Information Window"){#h367436
.jumptemplate target="_self"}** command (on the **Grid** tab, in the
**Layer** panel, click **Layer \> Information**) after the import is
complete.
