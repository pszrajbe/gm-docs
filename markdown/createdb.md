##### CreateDB Method (MFStudyArea - GeoMedia Grid) {#t380767 .heading5}

The CreateDB method creates a table attached to the Study Area, in which
all feature records for the Study Area are stored. The method always
checks for the existence of such a table before creating one. It returns
\"True\" when the feature table has been successfully added, and
\"False\" when it has not been successfully attached.

## Syntax {#p34836714 .heading2 fragmentid="5002"}

`object.CreateDB`{.monospace}

## Elements {#p34836716 .heading2 fragmentid="321635"}

*object*

Required. The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
.jumptemplate target="_self"} object

## Remarks {#p34836719 .heading2 fragmentid="146480"}

This method is called internally as part of the
[AddMFStudyArea](addmfstudyarea.htm "AddMFStudyArea Method (MFConnection - GeoMedia Grid)"){#h383044
.jumptemplate target="_self"} method of the
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"} object. It should not be used directly.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
