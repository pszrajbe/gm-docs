##### IntoNetworkMap Property (MFSpread - Keigan Grid) {#t382504 .heading5}

The IntoNetworkMap property supplies values that define for each cell
the directions from which distance can be measured. There are eight
possible directions and each one is assigned a value as shown below.

![](385862.gif){#f385862 .embeddedgiffiletemplate height="175"
width="400" vspace="0" hspace="0" align="bottom" border="0"}

A cell data value matching one of the directional values means that only
the distance from the cell in that direction is computed. If the value
is equal to the sum of two or more of the directional values, then
distances from cells in each of those directions are computed. For
example, if the cell data value were (32 + 64 + 128) = 224, then
distances from the cells diagonally below and to the left, directly
below, and diagonally below and to the right would be computed.

## Syntax {#p35352425 .heading2 fragmentid="5002"}

`object.IntoNetworkMap`{.monospace}

## Elements {#p35352427 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSpread](mfspread.htm "MFSpread Object (Keigan Grid)"){#h384937
.jumptemplate target="_self"} object.

## DataType {#p35352430 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35352432 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
