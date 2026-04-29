##### Import a DTED File {#t367242 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

DEM data in Digital Terrain Elevation Data (DTED®) format has been
developed by the National Imagery and Mapping Agency (NIMA), now called
National Geospatial-Intelligence Agency (NGA), in support of military
applications.

The DTED format for level 0, 1 and 2 is described in U.S. Military
Specification Digital Terrain Elevation Data (DTED) MIL-PRF-89020B, and
among other parameters describes the resolution for each level as:

- Level 0 has a post spacing of 30
  [arcseconds](glossary.htm#o368979 "Arcsecond"){#h372624 .jumptemplate
  target="_self"} in
  [latitude](glossary.htm#o369001 "Latitude"){#h372625 .jumptemplate
  target="_self"} direction (approximately 900 meters).
- Level 1 has a post spacing of approximately 90 meters which results in
  the following table:

  ------ ------------------------- ----------------------------- ------------------------------
  Zone   latitude                  interval latitude (arc sec)   interval longitude (arc sec)
  I      0°--50° (North--South)    3                             3
  I      50°--70° (North--South)   3                             6
  I      70°--75° (North--South)   3                             9
  I      75°--80° (North--South)   3                             12
  I      80°--90° (North--South)   3                             18
  ------ ------------------------- ----------------------------- ------------------------------

- Level 2 has a post spacing of 1 arcsecond (approximately 30 meters).

In addition to the levels noted above, three additional levels (namely
3, 4, and 5) at increasing resolution have been proposed, but these have
not yet been standardized.

The Import Wizard supports DTED level 0 (\".dt0\"), level 1 (\".dt1\"),
and level 2 (\".dt2\"). DTED data is stored in a big Endean format where
negative numbers are signed magnitude. DTED files also include cell
resolution and location information.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not natively
supported and therefore DTED files having non-square cells are
automatically reprojected into square cells using a [bilinear
interpolation](reprojectcopy-details.htm "Reproject/Copy to a Study Area"){#h367434
.jumptemplate target="_self"} process.

This interpolation process uses the higher cell resolution dimension as
the target cell resolution. For example, if a DTED file is 3 arcseconds
by 9 arcseconds, the target cell resolution is 3 arcseconds. Meta-data
about this transformation process is written to the
[History](history-details.htm "History"){#h367438 .jumptemplate
target="_self"} of each file.

### Inputs {#inputs .heading3}

In the first screen of the **[Import
wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}**, specify the file(s) to be imported.
Files in DTED format can be imported using either the Import single file
or the Import multiple files options.

No additional user inputs are required to import (a) grid file(s) in
DTED format.
