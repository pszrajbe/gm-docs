# PixelTolerance Property

### Description

The **PixelTolerance** property sets or gets the locate point radius
used by the smart locate server. This radius is specified in pixels.

### Syntax

object.**PixelTolerance**

### Elements

**object**

Required. The **SmartLocateService** object.

### DataType

Read-write Long

### Remarks

The pixel tolerance specifies the length of the radius from the locate
point used to locate objects. For example, if the pixel tolerance is set
to 10, all objects that intersect (or lie completely within) a circle
with a radius of 10 pixels are included in the **LocatedObjects**
collection object.

This property should be set before using the **Locates** object.
