##### Create Method (MFFeature - Grid Analysis) {#t380718 .heading5}

The Create method, although visible, should not be used directly. The
[AddMFFeature](addmffeature.htm "AddMFFeature Method (MFStudyArea - Grid Analysis)"){#h383155
.jumptemplate target="_self"} method of the
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object calls the Create method internally
after creating an
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956
.jumptemplate target="_self"} object. The Create method initializes the
object, instantiating all needed objects into memory.

## Syntax {#p34811731 .heading2 fragmentid="5002"}

`object.Create(MyStudyArea,MyConnection)`{.monospace}

## Elements {#p34811733 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956_2
.jumptemplate target="_self"} object.

*MyStudyArea*

Required. The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951_2
.jumptemplate target="_self"} object defining the study area to which
the feature belongs.

*MyConnection*

Required. The
[MFConnection](mfconnection.htm "MFConnection Object (Grid Analysis)"){#h382982
.jumptemplate target="_self"} object defining the connection to which
the study area belongs.

## Remarks {#p34811740 .heading2 fragmentid="146480"}

Use the
[AddMFFeature](addmffeature.htm "AddMFFeature Method (MFStudyArea - Grid Analysis)"){#h383155_2
.jumptemplate target="_self"} method of the
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951_3
.jumptemplate target="_self"} object, rather than the Create method, to
create a new feature.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
