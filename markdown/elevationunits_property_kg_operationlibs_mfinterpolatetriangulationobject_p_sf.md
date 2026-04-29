##### ElevationUnits Property (SourceFeature - Keigan Grid) {#t382235 .heading5}

The ElevationUnits property is used to identify the storage units of the
values specified by the ElevationSource property.

## Syntax {#p35320365 .heading2 fragmentid="5002"}

`object.ElevationUnits`{.monospace}

## Elements {#p35320367 .heading2 fragmentid="321635"}

*object*

Required. The
[SourceFeature](sourcefeature_object.htm "SourceFeature Object (Keigan Grid)"){#h385441
.jumptemplate target="_self"} object.

## DataType {#p35320370 .heading2 fragmentid="417352"}

Intergraph.GeoMediaGrid.MFEngine.MFLinearUnits, read-write

## Remarks {#p35320372 .heading2 fragmentid="146480"}

If the ElevationUnits property is set to mfNone or the same as the
MFOInterpolationTriangulation.OutputUnits, a value conversion will not
be needed. If the ElevationUnits do not match the Output units, a
conversion will be made from ElevationUnits to
MFOInterpolationTriangulation.OutputUnits.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
