##### MapPathExists Method (MFFeature - Grid Analysis) {#t380727 .heading5}

The MapPathExists method verifies that a raster map file exists on disk,
and returns \"True\" when this is the case.

## Syntax {#p34816128 .heading2 fragmentid="5002"}

`object.MapPathExists`{.monospace}

## Elements {#p34816130 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956
.jumptemplate target="_self"} object.

## Remarks {#p34816133 .heading2 fragmentid="146480"}

While the MapPathExists methods checks for a single feature, the
[VerifyStudyPath](verifystudypath.htm "VerifyStudyPath Method (MFStudyArea - Grid Analysis)"){#h383168
.jumptemplate target="_self"} method of the
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object does a path check for all features
in the study area.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
