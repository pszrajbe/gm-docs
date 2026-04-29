### MFRadiate Object (Keigan Grid) {#t382328 .heading3}

The MFRadiate object creates an output layer that identifies the cells
that are visible from specified viewing locations, given terrain,
obstructions, and the characteristics of the viewing locations.

![](385597.gif){#f385597 .embeddedgiffiletemplate height="148"
width="397" vspace="0" hspace="0" align="bottom" border="0"}

In order to execute the Radiate operation, the
[ViewerMap](viewermap.htm "ViewerMap Property (MFRadiate - Keigan Grid)"){#h385599
.jumptemplate target="_self"} and
[SourceMap](sourcemap_kg_operationlibs_mfradiateobject_p.htm "SourceMap Property (MFRadiate - Keigan Grid)"){#h385600
.jumptemplate target="_self"} properties must be defined. The layers
referenced by these properties (and by the
[ObstructionMap](obstructionmap.htm "ObstructionMap Property (MFRadiate - Keigan Grid)"){#h385601
.jumptemplate target="_self"} property, if it is used) must have the
same orientation, origin, cell resolution, and coverage.

## Properties {#p35335352 .heading2 fragmentid="900"}

- [[ObstructionMap](obstructionmap.htm "ObstructionMap Property (MFRadiate - Keigan Grid)"){#h385601_2
  .jumptemplate target="_self"}]{#p35335353}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfradiateobject_p.htm "ProgressIndicator Property (MFRadiate - Keigan Grid)"){#h385602
  .jumptemplate target="_self"}]{#p35335354}
- [[ResultMap](resultmap_kg_operationlibs_mfradiateobject_p.htm "ResultMap Property (MFRadiate - Keigan Grid)"){#h385603
  .jumptemplate target="_self"}]{#p35335355}
- [[SourceMap](sourcemap_kg_operationlibs_mfradiateobject_p.htm "SourceMap Property (MFRadiate - Keigan Grid)"){#h385600_2
  .jumptemplate target="_self"}]{#p35335356}
- [[VerticalExposure](verticalexposure.htm "VerticalExposure Property (MFRadiate - Keigan Grid)"){#h385604
  .jumptemplate target="_self"}]{#p35335357}
- [[ViewBearingFrom](viewbearingfrom.htm "ViewBearingFrom Property (MFRadiate - Keigan Grid)"){#h385605
  .jumptemplate target="_self"}]{#p35335358}
- [[ViewBearingTo](viewbearingto.htm "ViewBearingTo Property (MFRadiate - Keigan Grid)"){#h385606
  .jumptemplate target="_self"}]{#p35335359}
- [[ViewerMap](viewermap.htm "ViewerMap Property (MFRadiate - Keigan Grid)"){#h385599_2
  .jumptemplate target="_self"}]{#p35335360}
- [[ViewingDistance](viewingdistance.htm "ViewingDistance Property (MFRadiate - Keigan Grid)"){#h385607
  .jumptemplate target="_self"}]{#p35335361}
- [[ViewingHeight](viewingheight.htm "ViewingHeight Property (MFRadiate - Keigan Grid)"){#h385608
  .jumptemplate target="_self"}]{#p35335362}

The properties of the MFRadiate object supply the following information
and controls:

- [Define the location and height of viewing obstructions, such as
  trees, buildings, or towers, that are not included in the surface or
  terrain layer.]{#p35335364}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35335365}
- [Define the output map.]{#p35335366}
- [Specify a map of elevation data.]{#p35335367}
- [Specify an exposure angle to be added to the minimum line of
  sight.]{#p35335368}
- [Define the limiting compass range for viewing, measured in degrees
  relative to the map azimuth.]{#p35335369}
- [Define viewing locations.]{#p35335370}
- [Give the maximum straight-line distance to which the viewshed is to
  be determined.]{#p35335371}
- [Specify the viewer eye height above ground level.]{#p35335372}

## Methods {#p35335373 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfradiateobject_m.htm "Execute Method (MFRadiate - Keigan Grid)"){#h385609
  .jumptemplate target="_self"}]{#p35335374}

The Execute method results in a new map created according to the
properties of the MFRadiate object.

## Remarks {#p35335376 .heading2 fragmentid="146480"}

The Radiate operation is used to define \"viewsheds.\" It could be used
to identify which potential logging areas would be visible from a
highway, to determine the intervisibility between two wilderness
campsites, or to assess the visual impact the siting of communications
towers would have on an urban area.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
