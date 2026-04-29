**PlacementType Constants**

Constant Value Meaning

*gmgpsPrimitive* 1 Creates a single geometry of any type, defined by the
PlacementMode.

***gmgpsCompositeArea*** 2 Creates a single composite polygon.

***gmgpsCompositeLinear*** 3 Creates a single composite polyline.

***gmgpsCollection*** 4 Creates a collection of geometries corresponding
to the PlacementModes used.

***gmgpsAutoPoint*** 5 Creates a single geometry or collection of
geometries if more than one geometry is placed. The geometries in the
collection correspond to the PlacementMode(s) used.

***gmgpsAutoArea*** 6 Creates a single geometry, composite geometry, or
collection of geometries, depending on the number and type of
PlacementMode(s) used.

***gmgpsAutoLinear*** 7 Creates a single geometry, composite geometry,
or collection of geometries depending on the number and type of
PlacementMode(s) used.
