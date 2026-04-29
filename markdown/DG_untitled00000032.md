**EnableRasterSnapType Constants**

**Constant Value Meaning**

*GmssNoRasterSnaps* 0 No raster snaps.

***GmssSnapToRasterCenter*** 1 Snap to raster center.

***GmssSnapToRasterEndOfLine*** 2 Snap to end of raster line.

***GmssSnapToRasterIntersection*** 4 Snap to a raster intersection.

***GmssSnapToRasterCorner*** 8 Snap to a corner of the raster.

***GmssSnapToRasterOpenSymbol*** 16 Snap to an open raster symbol.

***GmssSnapToRasterClosedSymbol*** 32 Snap to a closed raster symbol.

***GmssAllRasterSnaps*** 63 Snap to any raster location.

**Priority of Raster snaps from Highest to Lowest**

1.  EndOfLine
2.  Intersection
3.  Corner
4.  Open/Closed Symbol
5.  Center

The snaps have an implied priority. EndOfLine, Intersection, Corner, and
Open/Closed Symbol have a higher priority than Center and are chosen
based on the smallest raster snap distance.
