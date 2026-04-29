##### GeomorphicType (SourceFeature - Keigan Grid) {#t382236 .heading5}

The GeomorphicType property determines how geometries are handled during
the triangulation process.

## Syntax {#p35320387 .heading2 fragmentid="5002"}

`object.GeomorphicType`{.monospace}

## Elements {#p35320389 .heading2 fragmentid="321635"}

**object**

Required. The
[SourceFeature](sourcefeature_object.htm "SourceFeature Object (Keigan Grid)"){#h385441
.jumptemplate target="_self"} object.

## DataType {#p35320392 .heading2 fragmentid="417352"}

DTMSSupportDotNet.GeomorphicType, read-write

## Remarks {#p35320394 .heading2 fragmentid="146480"}

The possible values for GeomorphicType are:

**RegularPoint**: Points that impose no restrictions on formation of
triangles.

**BreakLine**: No triangles are created across a breakline.  Instead,
triangle edges will trace a breakline and emanate outward.

**Contour**: Triangulation will be restricted to conform to contour
lines.

**InteriorBoundary**: No triangles are created outside any area feature
that is defined as a collection boundary.

**ExteriorBoundary**: No triangles are created inside any area feature
that is defined as an obscure area.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
