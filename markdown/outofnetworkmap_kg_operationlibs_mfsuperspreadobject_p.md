##### OutOfNetworkMap Property (MFSuperSpread - Keigan Grid) {#t382541 .heading5}

The OutOfNetworkMap property supplies values that define for each cell
the directions moving out of the cell for which distance can be
measured. There are eight possible directions and each one is assigned a
value as shown below.

![](385916.gif){#f385916 .embeddedgiffiletemplate height="175"
width="400" vspace="0" hspace="0" align="bottom" border="0"}

A cell data value matching one of the directional values means that only
the distance to the cell in that direction is computed. If the value is
equal to the sum of two or more of the directional values, then
distances to cells in each of those directions are computed. For
example, if the cell data value were (2 + 4 + 16) = 22, then distances
to the cells directly above, diagonally up and to the right, and
directly to the right would be computed.

## Syntax {#p35367506 .heading2 fragmentid="5002"}

`object.OutOfNetworkMap`{.monospace}

## Elements {#p35367508 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSuperSpread](mfsuperspread.htm "MFSuperSpread Object (Keigan Grid)"){#h384938
.jumptemplate target="_self"} object.

## DataType {#p35367511 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35367513 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
