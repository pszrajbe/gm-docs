##### LatLongGeometry Property (KGInsolation - Keigan Grid) {#t381940 .heading5}

The LatLongGeometry property specifies the
[MFGeometry](mfgeometry.htm "MFGeometry Object (Keigan Grid)"){#h383238
.jumptemplate target="_self"} object that provides the map geometry (the
mathematical model defining the relationship between map coordinates and
real world coordinates) associated with the
[SoureMap](sourcemap_kg_operationlibs_kginsolation_p.htm "SourceMap Property (KGInsolation - Keigan Grid)"){#h385021
.jumptemplate target="_self"} and used by the
[KGInsolation](kginsolation.htm "KGInsolation Object (Keigan Grid)"){#h385026
.jumptemplate target="_self"} object. The coordinate units of the
[SoureMap](sourcemap_kg_operationlibs_kginsolation_p.htm "SourceMap Property (KGInsolation - Keigan Grid)"){#h385021_2
.jumptemplate target="_self"} geometry **MUST** be of type
Latitude/Longitude (*mfDecimalDegrees*, *mfDecimalDegreesMinutesSeconds*
or ,*mfDegreesMinutesSeconds* ).

## Syntax {#p35264101 .heading2 fragmentid="5002"}

`object.LatLongGeometry`{.monospace}

## Elements {#p35264103 .heading2 fragmentid="321635"}

*object*

Required. The
[KGInsolation](kginsolation.htm "KGInsolation Object (Keigan Grid)"){#h385026_2
.jumptemplate target="_self"} object.

## DataType {#p35264106 .heading2 fragmentid="417352"}

[MFGeometry](mfgeometry.htm "MFGeometry Object (Keigan Grid)"){#h383238_2
.jumptemplate target="_self"}

## Remarks {#p35264108 .heading2 fragmentid="146480"}

Test the
[SoureMap](sourcemap_kg_operationlibs_kginsolation_p.htm "SourceMap Property (KGInsolation - Keigan Grid)"){#h385021_3
.jumptemplate target="_self"} Geometry to ensure that the units are of
type *mfDecimalDegrees*, *mfDecimalDegreesMinutesSeconds* or
,*mfDegreesMinutesSeconds*. Throw an error that the user must build an
unprojected geometry for the
[SoureMap](sourcemap_kg_operationlibs_kginsolation_p.htm "SourceMap Property (KGInsolation - Keigan Grid)"){#h385021_4
.jumptemplate target="_self"}.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
