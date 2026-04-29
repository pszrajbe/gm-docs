##### OpenMFDB Method (MFConnection - GeoMedia Grid) {#t380680 .heading5}

The OpenMFDB method either opens the Study Area table, or if one does
not exist, creates one. When an existing Study Area table is opened, all
the Study Areas are added to the Study Area collection.

## Syntax {#p34799153 .heading2 fragmentid="5002"}

`object.OpenMFDB`{.monospace}

## Elements {#p34799155 .heading2 fragmentid="321635"}

*object*

Required. The
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"} object

## Remarks {#p34799158 .heading2 fragmentid="146480"}

When the open is successful, a \"True\" is returned; when the open is
not successful, a \"False\" is returned.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
