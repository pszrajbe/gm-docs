##### Import a MrSID File {#t367252 .heading5}

Multiresolution Seamless Image Database (MrSID^®^) is a lossless/lossy
wavelet compression image format that was developed by LizardTech, Inc.
This file format has been optimized to compress remotely sensed data
such as aerial photographs and satellite imagery. The MrSID compression
encoder divides the image into zoom levels, sub-bands, sub-blocks and
bit-planes. After this initial encoding, additional optimization can be
used to increase the compression ratio. While 2:1 compression ratios may
be achieved in a lossless fashion, higher compression rates are lossy.  

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Overview information is not
imported during this process.

### Inputs {#inputs .heading3}

MrSID formatted files can be imported using either the **Import single
file** or the **Import multiple files** options.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} MrSID files can contain
coordinate/projection information internally (i.e. within the MrSID
files) or externally (that is, using SDW and/or CSF files).

If the data to be imported stores the coordinate information externally,
you will need to specify a CSF. Further to this, a MrSID world file may
also be needed. If this is the case, the MrSID world file must be in the
same location as the MrSID file, and must have the same file name, with
the extension *.sdw*.
