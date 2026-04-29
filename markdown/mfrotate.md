### MFRotate Object (Keigan Grid) {#t382387 .heading3}

The MFRotate object produces an output map having the same cell
resolution and informational content as the input map, but with a
different, specified, azimuth. The resulting map layer is equivalent to
rotating the source map layer around a pivot point, which can be either
the center of the map or a different, specified point. The resulting
output map layer is large enough to accomodate the entire source map and
will typically have wedges of [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} zone on all four sides.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

![](385686.gif){#f385686 .embeddedgiffiletemplate height="237"
width="459" vspace="0" hspace="0" align="bottom" border="0"}

In order to execute the Rotate operation, the
[SourceMap](sourcemap_kg_operationlibs_mfrotateobject_p.htm "SourceMap Property (MFRotate - Keigan Grid)"){#h385688
.jumptemplate target="_self"}, and
[CenterOfMap](centerofmap.htm "CenterOfMap Property (MFRotate - Keigan Grid)"){#h385689
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35524792 .heading2 fragmentid="900"}

- [[AroundColumn](aroundcolumn.htm "AroundColumn Property (MFRotate - Keigan Grid)"){#h385690
  .jumptemplate target="_self"}]{#p35524793}
- [[AroundRow](aroundrow.htm "AroundRow Property (MFRotate - Keigan Grid)"){#h385691
  .jumptemplate target="_self"}]{#p35524794}
- [[ByDegrees](bydegrees.htm "ByDegrees Property (MFRotate - Keigan Grid)"){#h385692
  .jumptemplate target="_self"}]{#p35524795}
- [[CenterOfMap](centerofmap.htm "CenterOfMap Property (MFRotate - Keigan Grid)"){#h385689_2
  .jumptemplate target="_self"}]{#p35524796}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfrotateobject_p.htm "ProgressIndicator Property (MFRotate - Keigan Grid)"){#h385693
  .jumptemplate target="_self"}]{#p35524797}
- [[ResultMap](resultmap_kg_operationlibs_mfrotateobject_p.htm "ResultMap Property (MFRotate - Keigan Grid)"){#h385694
  .jumptemplate target="_self"}]{#p35524798}
- [[SourceMap](sourcemap_kg_operationlibs_mfrotateobject_p.htm "SourceMap Property (MFRotate - Keigan Grid)"){#h385688_2
  .jumptemplate target="_self"}]{#p35524799}

The properties of the MFRotate object provide the following information
and controls:

- [Specify the column and row coordinates of the point around which the
  input map is rotated.]{#p35524801}
- [Specify the number of degrees that the output map azimuth differs
  from that of the input map.]{#p35524802}
- [Specify that the map will be rotated around its geometric
  center.]{#p35524803}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35524804}
- [Define the output map.]{#p35524805}
- [Specify the input map.]{#p35524806}

## Methods {#p35524807 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfrotateobject_m.htm "Execute Method (MFRotate - Keigan Grid)"){#h385695
  .jumptemplate target="_self"}]{#p35524808}

The Execute method results in a new map created according to the
properties of the MFRotate object.

## Remarks {#p35524810 .heading2 fragmentid="146480"}

The Rotate operation is used to register raster maps having different
orientations so that they can be used together for spatial analysis
operations. One common use is to correct maps that have been scanned at
90 degrees to their proper orientation.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
