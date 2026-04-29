##### Import a GeoTIFF File {#t367244 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

A TIFF file (Tag(ged) Image File Format) is a raster image file with the
extension \".tif\". GeoTIFF is a specification for imbedding geographic
information, such as projections, datums, etc., associated with remote
sensing or cartographic raster data, in TIFF files, as tags. The
geographic data can then be used to correctly position the image. Grid
Analysis detects the GeoTIFF content as image or elevation data, and
assigns the proper colors (for images) or elevation values (for
elevations) to each cell.  Both TIFF and GeoTIFF are public domain
formats.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not
supported.

If you wish to import a TIFF with a World file, please see the [TIFF
with a World
file](importtif-details.htm "Import a TIFF File with a World File"){#h367828
.jumptemplate target="_self"} document.

### Inputs {#inputs .heading3}

In the first screen of the **[Import
Wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}**, specify the file(s) to be imported.
Files in GeoTIFF format can be imported using either the **Import single
file** or the **Import multiple files** options.

When using the **Import single file option**, the user will be prompted
to specify whether the file being imported is a GeoTIFF or a TIFF with
world file. Select GeoTIFF and click **OK**.

No additional user inputs are required to import (a) grid file(s) in
GeoTIFF format.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The data units are not obtained
from the source data.  The user will need to assign them using the
**[Information](information-details.htm "Layer Information Window"){#h367436
.jumptemplate target="_self"}** command (on the **Grid** tab, in the
**Layer** panel, click **Layer \> Information**) after the import is
complete.
