##### ProgressDescription Property (MFInterpolateTriangulation - Keigan Grid) {#t382227 .heading5}

The ProgressDescription indicates the current phase of processing for
the MFOInterpolationTriangulation.

## Syntax {#p35320242 .heading2 fragmentid="5002"}

`object.ProgressDescription`{.monospace}

## Elements {#p35320244 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolateTriangulation](mfinterpolatetriangulation_object.htm "MFInterpolateTriangulation Object (Keigan Grid)"){#h383673
.jumptemplate target="_self"} object.

## DataType {#p35320247 .heading2 fragmentid="417352"}

ProgressPhase, read-only

## Remarks {#p35320249 .heading2 fragmentid="146480"}

The value of the property is an enumeration indicating the current
processing phase, which will be None if processing is complete, or if
processing has not started. The possible values are:

- [None]{#p35320251}
- [Geometry]{#p35320252}
- [Triangulation]{#p35320253}
- [Clipping]{#p35320254}
- [SamplingGrid]{#p35320255}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
