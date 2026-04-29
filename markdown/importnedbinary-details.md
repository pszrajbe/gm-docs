##### Import a USGS NED Binary File {#t367249 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

USGS raster NED (National Elevation Dataset) files are available in a
number of formats, including band interleaved Binary, with the extension
*.bil*. BIL is a non-proprietary format consisting of an integer binary
file with accompanying ASCII descriptor files, with the extension
*.hdr*. Coordinate system information (either geographic or projection)
is supplied by a separate Coordinate System File (CSF).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not
supported.

### Inputs {#inputs .heading3}

Files in USGS NED Binary format must be imported using the **Import
single file** option. A **Source file** and a **Coordinate System File**
must be specified.

The *.hdr* (Header) file should look something like this:

``` preformatted
BYTEORDER     I
LAYOUT     BIL
NROWS     2317
NCOLS     3481
NBANDS     1
NBITS     16
BANDROWBYTES     6962
TOTALROWBYTES     6962
BANDGAPBYTES     0
```

No additional user inputs are required to import a grid file in USGS NED
Binary format.

For more information about using the Grid Analysis Import wizard, refer
to the [Import File(s)
Overview](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"} page.
