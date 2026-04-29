##### Import an ECW File {#t367243 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

The Enhanced Compression Wavelet (ECW) is an open standard wavelet
compression image format that was developed by Earth Resource Mapping.
This file format has been optimized to compress imagery with fine
alternating contrast. These data sources include aerial photographs
and/or satellite images. This format employees a lossy compression
method. A lossy compression method is one where the process of
compression and decompression can result in a data source that may be
slightly different from the original.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Overview information is not
imported during this process.

### Inputs {#inputs .heading3}

ECW-formatted files can be imported using either the **Import single
file** or the **Import multiple files** options.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} ECW files contain coordinate
system information such as cell resolution, number of rows, and number
of columns internally (i.e. within the ECW file). However, image
projection information is not stored internally and as a result, you
will always be prompted to specify a CSF when importing an ECW file.
