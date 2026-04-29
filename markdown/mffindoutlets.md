### MFFindOutlets Object (Keigan Grid) {#t382080 .heading3}

The FindOutlets operation was developed as part of a collection of
operations used for hydrological analysis. It is intended for use with a
map of elevation values and a map defining watersheds, such as that
produced by the
[MFFindWatersheds](mffindwatersheds.htm "MFFindWatersheds Object (Keigan Grid)"){#h384957
.jumptemplate target="_self"} object. On a watershed by watershed basis,
the operation looks at those cells adjacent to the watershed boundary
and finds the outlet, that is, the cell with the lowest elevation value.
The result map is based on the elevation map, with those cells within
each watershed having elevation values less than the outlet value being
reassigned the value of the outlet.

## Properties {#p35304372 .heading2 fragmentid="900"}

- [[ElevationMap](elevationmap_kg_operationlibs_mffindoutletsobject_p.htm "ElevationMap Property (MFFindOutlets - Keigan Grid)"){#h385217
  .jumptemplate target="_self"}]{#p35304373}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mffindoutletsobject_p.htm "ProgressIndicator Property (MFFindOutlets - Keigan Grid)"){#h385218
  .jumptemplate target="_self"}]{#p35304374}
- [[ResultMap](resultmap_kg_operationlibs_mffindwatershedsobject_p.htm "ResultMap Property (MFFindWatersheds - Keigan Grid)"){#h385219
  .jumptemplate target="_self"}]{#p35304375}
- [[ZoneMap](zonemap_kg_operationlibs_mffindoutletsobject_p.htm "ZoneMap Property (MFFindOutlets - Keigan Grid)"){#h385220
  .jumptemplate target="_self"}]{#p35304376}

The properties of the MFFindOutlets object supply the following
information and controls:

- [Define the map of elevation values used as input]{#p35304378}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35304379}
- [Define the output map.]{#p35304380}
- [Define the map delineating drainage basins.]{#p35304381}

## Methods {#p35304382 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mffindoutletsobject_m.htm "Execute Method (MFFindOutlets - Keigan Grid)"){#h385221
  .jumptemplate target="_self"}]{#p35304383}

The Execute method results in a new map created according to the
properties of the MFFindOutlets object.

## Remarks {#p35304385 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
