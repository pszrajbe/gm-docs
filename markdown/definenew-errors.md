##### Define New Troubleshooting {#t367231 .heading5}

Here are error messages that may be encountered while using this
command, and some suggested remedies:

### WARNING!!! You are about to define a Study Area in an unprojected workspace. Distance Measurements may be inaccurate. {#warning-you-are-about-to-define-a-study-area-in-an-unprojected-workspace.-distance-measurements-may-be-inaccurate. .heading3}

When unprojected data has been imported, or a workspace is unprojected,
the cell resolution of the grid layer may not match that of the
resulting Study Area (this can be checked by comparing the cell
resolutions reported in the
**[Information](information-details.htm "Layer Information Window"){#h367436
.jumptemplate target="_self"}** command and in the
**[Select](select-details.htm "Select a Study Area"){#h367431
.jumptemplate target="_self"}** command). If the two cell resolutions do
not match, the results of commands that make use of distance
measurements (for example, **[Area](area-details.htm "Area"){#h367805
.jumptemplate target="_self"}**,
**[Buffer](buffer-details.htm "Buffer"){#h367581 .jumptemplate
target="_self"}**,
**[Distance/Cost](distancecost-details.htm "Distance/Cost"){#h367582
.jumptemplate target="_self"}**,
**[Perimeter](perimeter-details.htm "Perimeter"){#h367806 .jumptemplate
target="_self"}**) will be compromised. To resolve this problem, define
a [New Study
Area](definenew-details.htm "Define a New Study Area"){#h367429
.jumptemplate target="_self"} based upon a known projection; then, use
the
**[Reproject](reprojectcopy-details.htm "Reproject/Copy to a Study Area"){#h367434
.jumptemplate target="_self"}** command to reproject the unprojected
layer(s) into the new Study Area.

[Define New](definenew-details.htm "Define a New Study Area"){#h367429_2
.jumptemplate target="_self"}
