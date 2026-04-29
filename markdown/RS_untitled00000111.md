**Image Position Constants**

Constant Value Meaning

***gmipGeoTIFF*** 1 Determine position using GeoTIFF information

***gmipGeoTie*** 2 Determine position using GeoTIE information

***gmipByHeader*** 3 Determine position using header information

***gmipDOQ*** 4 Determine position using DOQ information

***gmipWorldFile*** 5 Determine position using world file information

***gmipDefault*** 6 Determine position using best possible method

***gmipNativeWithCS*** 7 Determine position using image-specific
information and returning a coordinate system.

***gmipNativeWithoutCS*** 8 Determine position using image-specific
information and not returning a coordinate system.

**Note**: Both *gmipNativeWithCS* and *gmipNativeWithoutCS* are
raster-engine specific. That is, you must have a raster engine that will
support the position info of the given image for either of these
constants to be valid choices. For example, to georeference an ECW image
using the position information native to the ECW format, you would
specify *gmipNativeWithoutCS*. This works because the position info in
an ECW file (excluding the coordinate system) can be correctly
interpreted by the delivered ECW raster engine.
