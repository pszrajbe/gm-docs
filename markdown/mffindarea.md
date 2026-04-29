### MFFindArea Object (Keigan Grid) {#t382069 .heading3}

The FindArea operation was developed as part of a collection of
operations used for hydrological analysis. It is intended for use with a
map of flow accumulation values, such as that produced by the
[Accumulation](mfaccumulation.htm "MFAccumulation Object (Keigan Grid)"){#h384914
.jumptemplate target="_self"} operation. The operation considers a
stream segment within a user-defined study area (defined by the
[Bounds](bounds_kg_operationlibs_mffindareaobject_p.htm "Bounds Property (MFFindArea - Keigan Grid)"){#h385202
.jumptemplate target="_self"} property), and finds the point along the
stream at which the area of the upstream drainage basin most closely
approaches, without exceeding, a threshold value defined by the
[Limit](limit.htm "Limit Property (MFFindArea - Keigan Grid)"){#h385203
.jumptemplate target="_self"} property. The output of the operation is
that point, or, when more than one point have an upstream drainage basin
with the same area satisfying the conditions, the collection of such
points.

## Properties {#p35304282 .heading2 fragmentid="900"}

- [[Bounds](bounds_kg_operationlibs_mffindareaobject_p.htm "Bounds Property (MFFindArea - Keigan Grid)"){#h385202_2
  .jumptemplate target="_self"}]{#p35304283}
- [[FlowAccumulation](flowaccumulation.htm "FlowAccumulation Property (MFFindArea - Keigan Grid)"){#h385204
  .jumptemplate target="_self"}]{#p35304284}
- [[Limit](limit.htm "Limit Property (MFFindArea - Keigan Grid)"){#h385203_2
  .jumptemplate target="_self"}]{#p35304285}
- [[Points](points.htm "Points Property (MFFindArea - Keigan Grid)"){#h385205
  .jumptemplate target="_self"}]{#p35304286}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mffindareaobject_p.htm "ProgressIndicator Property (MFFindArea - Keigan Grid)"){#h385206
  .jumptemplate target="_self"}]{#p35304287}
- [[Streamline](streamline.htm "Streamline Property (MFFindArea - Keigan Grid)"){#h385207
  .jumptemplate target="_self"}]{#p35304288}

The properties of the MFFindArea object supply the following information
and controls:

- [The location and extent of the study area.]{#p35304290}
- [A map of flow accumulation values.]{#p35304291}
- [The drainage basin area threshold value.]{#p35304292}
- [The collection of points corresponding to the location on the stream
  segment at which the upstream drainage basin most closely approaches,
  without exceeding, the threshold value.]{#p35304293}
- [Indicate the computational progress of the operation and allow
  cacellation]{#p35304294}
- [A raster linear feature defining the stream segment being
  considered.]{#p35304295}

## Methods {#p35304296 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mffindareaobject_m.htm "Execute Method (MFFindArea - Keigan Grid)"){#h385208
  .jumptemplate target="_self"}]{#p35304297}

The Execute method results in a new map created according to the
properties of the MFFindArea object.

## Remarks {#p35304299 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
