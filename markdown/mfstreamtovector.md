### MFStreamToVector Object (Keigan Grid) {#t382836 .heading3}

The StreamToVector translator uses as input a map of stream segments,
such as that produced by the
[MFStream](mfstream.htm "MFStream Object (Keigan Grid)"){#h384959
.jumptemplate target="_self"} object, and a map of runoff flow
directions, such as that produced by the
[MFFlowDirection](mfflowdirectionslide.htm "MFFlowDirectionSlide Object (Keigan Grid)"){#h384958
.jumptemplate target="_self"} object, and produces a collection of
vector polyline objects and associated database table. Each polyline
object represents a stream segment. The table values associated with the
polyline object include the unique segment value from the raster stream
segment map, a unique arc ID number, and Boolean values characterizing
the beginning and end of each segment as a head, an outlet, or a
junction.

## Properties {#p35426978 .heading2 fragmentid="900"}

- [[FlowDirectionMap](flowdirectionmap_kg_translatorlibs_mfstreamtovectorobject_p.htm "FlowDirectionMap Property (MFStreamToVector - Keigan Grid)"){#h386359
  .jumptemplate target="_self"}]{#p35426979}
- [[OutputGraphics](outputgraphics_kg_translatorlibs_mfstreamtovectorobject_p.htm "OutputGraphics Property (MFStreamToVector - Keigan Grid)"){#h386360
  .jumptemplate target="_self"}]{#p35426980}
- [[OutputTable](outputtable_kg_translatorlibs_mfstreamtovectorobject_p.htm "OutputTable Property (MFStreamToVector - Keigan Grid)"){#h386361
  .jumptemplate target="_self"}]{#p35426981}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfstreamtovectorobject_p.htm "ProgressIndicator Property (MFStreamToVector - Keigan Grid)"){#h386362
  .jumptemplate target="_self"}]{#p35426982}
- [[StreamLinkMap](streamlinkmap.htm "StreamLinkMap Property (MFStreamToVector - Keigan Grid)"){#h386363
  .jumptemplate target="_self"}]{#p35426983}

The properties of the MFStreamToVector object provide the following
information and controls:

- [Define the input map of flow direction values]{#p35426985}
- [Define the collection of polyline objects resulting from the
  translation.]{#p35426986}
- [Define the table of values associated with the polyline
  objects.]{#p35426987}
- [Indicate the computational progress of the translation and allow
  cancellation.]{#p35426988}
- [Define the input map of stream segments.]{#p35426989}

## Methods {#p35426990 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_translatorlibs_mfstreamtovectorobject_m.htm "Execute Method (MFStreamToVector - Keigan Grid)"){#h386364
  .jumptemplate target="_self"}]{#p35426991}

The methods of the MFStreamToVector object provide the following
controls and information:

- [Using as input raster maps of flow direction and stream segments,
  produce a collection of vector polyline objects and associated table
  of values.]{#p35426993}

## Remarks {#p35426994 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
