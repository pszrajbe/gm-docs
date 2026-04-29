##### Export Layer to TIFF Format/GeoTIFF {#t367159 .heading5}

On the **Grid** tab, in the **Layer** panel, click **Layer \> Export to
File.**

Tagged Image File Format (TIFF) is a standard raster graphic format for
Windows, Macintosh, and UNIX platforms.

A GeoTIFF is a public domain metadata standard which allows
geo-referencing information to be embedded within a TIFF file. This
additional information can include projection, coordinate system,
ellipsoid, and datum information. This information is used to establish
an exact spatial reference for the file.

In order to export a Grid Analysis layer to TIFF/GeoTIFF, the user must
specify a name and location for the exported file, and the preferred
output options. The geo-referencing information is automatically added
to the TIFF file, and thereby the command creates a properly encoded
GeoTIFF.

### Output options {#output-options .heading3}

**Data (32-bit)** -- export the input Grid Analysis layer as a 32-bit
GeoTIFF data file. Use this option if you want the cell values to be
written to the output file. This option is typically used for outputting
elevation data.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Cell values take precedence over
cell color (i.e. cell color is not output with this option).

**RGB (24-bit)** -- export the input Grid Analysis layer as a 24-bit
GeoTIFF color image. Use this option if you want the cell colors to be
written to the output file. This option is typically used for outputting
color data (e.g. shaded relief models).

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Cell colors take precedence over
cell data (that is, cell data is not output with this option).

**Grayscale (8-bit)** - export the input Grid Analysis layer as an 8-bit
GeoTIFF grayscale image (0=black, 255=white). Use this option if you
want the cell colors to be written as 8-bit grayscale. This option is
typically used for converting color information to grayscale.
