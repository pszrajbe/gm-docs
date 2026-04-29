### MFSpline Object (Keigan Grid) {#t382482 .heading3}

The Spline operation is an interpolation procedure designed to create a
smooth surface (such as a digital elevation model) from contour input
data. The Spline interpolation computes a surface that connects the data
points in a smooth, piece-wise fashion.

The equation used to compute the output values is:

![](385822.gif){#f385822 .embeddedgiffiletemplate height="362"
width="505" vspace="0" hspace="0" align="bottom" border="0"}

## Properties {#p35351329 .heading2 fragmentid="900"}

- [[BlockRadius](blockradius.htm "BlockRadius Property (MFSpline - Keigan Grid)"){#h385824
  .jumptemplate target="_self"}]{#p35351330}
- [[MaskMap](maskmap_kg_operationlibs_mfsplineobject_p.htm "MaskMap Property (MFSpline - Keigan Grid)"){#h385825
  .jumptemplate target="_self"}]{#p35351331}
- [[OutputPrecision](outputprecision_kg_operationlibs_mfsplineobject_p.htm "OutputPrecision Property (MFSpline - Keigan Grid)"){#h385826
  .jumptemplate target="_self"}]{#p35351332}
- [[OverlapRadius](overlapradius.htm "OverlapRadius Property (MFSpline - Keigan Grid)"){#h385827
  .jumptemplate target="_self"}]{#p35351333}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfsplineobject_p.htm "ProgressIndicator Property (MFSpline - Keigan Grid)"){#h385828
  .jumptemplate target="_self"}]{#p35351334}
- [[ResultMap](resultmap_kg_operationlibs_mfsplineobject_p.htm "ResultMap Property (MFSpline - Keigan Grid)"){#h385829
  .jumptemplate target="_self"}]{#p35351335}
- [[SourceMap](sourcemap_kg_operationlibs_mfslideobject_p.htm "SourceMap Property (MFSlide - Keigan Grid)"){#h385811
  .jumptemplate target="_self"}]{#p35351336}
- [[SufficientSamples](sufficientsamples.htm "SufficientSamples Property (MFSpline - Keigan Grid)"){#h385830
  .jumptemplate target="_self"}]{#p35351337}
- [[Tension](tension.htm "Tension Property (MFSpline - Keigan Grid)"){#h385831
  .jumptemplate target="_self"}]{#p35351338}

The properties of the MFSpline object provide the information and
controls to:

- [Specify the size of the block of cells to which a single spline
  calculation will be applied.]{#p35351340}
- [Restrict the operation to a portion of the input map.]{#p35351341}
- [Indicate the computational progress of the operation and allow
  cacellation.]{#p35351342}
- [Specify the precision of the interpolated data values and the output
  map.]{#p35351343}
- [Specify the maximum allowable size of the scanning window used to
  identify the data points contibuting the to interpolated value of a
  point.]{#p35351344}
- [Define the output map.]{#p35351345}
- [Specifiy the input map.]{#p35351346}
- [Specify the number of data points considered \"sufficient\" to
  perform a calculation.]{#p35351347}
- [Specify a scaling factor for horizontal distance.]{#p35351348}

## Methods {#p35351349 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfsplineobject_m.htm "Execute Method (MFSpline - Keigan Grid)"){#h385832
  .jumptemplate target="_self"}]{#p35351350}

The Execute method results in a new map, depicting a smooth surface,
created according to the properties of the MFSpline operation.

## Remarks {#p35351352 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
