##### SourceFeatures Property (MFInterpolateTriangulation - Keigan Grid) {#t382230 .heading5}

The SourceFeatures property contains a list of SourceFeatures that will
be used as a source for the geometry of the Triangulation model and
settings that define how each feature is processed.

## Syntax {#p35320285 .heading2 fragmentid="5002"}

`object.SourceFeatures`{.monospace}

## Elements {#p35320287 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolateTriangulation](mfinterpolatetriangulation_object.htm "MFInterpolateTriangulation Object (Keigan Grid)"){#h383673
.jumptemplate target="_self"} object.

## DataType {#p35320290 .heading2 fragmentid="417352"}

List\<Intergraph.GeoMediaGrid.Operations.MFOInterpolateTriangulation.SourceFeature\>,
read-only

## Remarks {#p35320292 .heading2 fragmentid="146480"}

The SourceFeatures property must have at least one SourceFeature and at
least three points from all features for an
MFOInterpolationTriangulation instance to create a valid ResultMap.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
