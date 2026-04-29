##### CopyTo Method (MFFeature - Grid Analysis) {#t380717 .heading5}

The CopyTo method copies the current feature to the Study Area specified
by the TargetStudyArea parameter. If the geographic projection of the
originating and target Study Areas are different, the data will be
reprojected to match that of the target Study Area.

If the CopyTo operation is successful, \"True\" is returned.

## Syntax {#p34811655 .heading2 fragmentid="5002"}

`object.CopyTo(TargetStudyArea)`{.monospace}

## Elements {#p34811657 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956
.jumptemplate target="_self"} object

*TargetStudyArea*

Required. The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object defining the Study Area to which
the raster map will be copied.

## Remarks {#p34811662 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
