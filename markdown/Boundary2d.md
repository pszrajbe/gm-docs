# Boundary2d Object

           

Description

A Boundary2d graphic object defines a closed 2-dimensional region and
displays with a solid-fill style or a hatch-fill style.  The region is
defined by a single outer shape and may contain multiple inner shapes
that define holes in the region.  Boundary2d objects can be created
using the methods on the Boundaries2d collection.  The Boundary2d
geometry is characterized by a list of related linear geometries such as
lines, arcs, and circles that define a closed region.

The Boundary2d display is controlled by the FillStyle object, which can
provide a solid-fill style or a hatch-fill style. The display
characteristics of a Boundary2d can be overridden using the methods and
properties on the BoundaryStyle2d object.

Copying Boundaries

When a Boundary2d object is copied to the clipboard with the Copy or Cut
method, the Boundary2d object on the clipboard is not related to any
bounding objects.  If this Boundary2d object is then pasted back into
the design, it appears without any connections to bounding objects.

To maintain the Boundary2d connections during a Copy or Cut and Paste
method operation, use the SelectSet object by creating a select set
containing the boundary and its bounding objects.  Then use the Copy or
Cut method of the SelectSet object.  Follow these same instructions when
using the Duplicate method.

Boundary Keypoints

A Boundary2d object has exactly one keypoint, which is also called the
FloodPoint.  When a Boundary2d object is selected, a handle is displayed
at the FloodPoint.  Whenever the boundary geometry is re-computed, such
as when a bounding object is modified, a new FloodPoint is automatically
calculated, only if the old FloodPoint is no longer contained within the
new boundary.  The KeyPointCount property always returns a value of
1.  Use the GetKeyPoint and GetFloodPoint methods to return the location
of the FloodPoint.

Transforming Boundaries

Unlike most other geometric objects, the Boundary2d object derives its
geometry from other geometric objects.  Because of this, the standard
methods that perform geometric transformations on most objects have no
effect on a Boundary2d object.

The Move, Rotate, Mirror and ScaleObject methods do not affect the
geometry of the Boundary2d object directly.  To transform a Boundary2d
object, transform its bounding objects and the Boundary2d object updates
accordingly.

Remarks

The BoundingObjects2d collection object provides access to the related
linear geometries.
