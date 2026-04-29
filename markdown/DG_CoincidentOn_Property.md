# CoincidentOn Property

### Description

The **CoincidentOn** property specifies if coincident geometry should be
collected.

### Syntax

object.**CoincidentOn**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Read-Write Boolean

### Remarks

CoincidentOn defaults to **True**.

Notes on Coincident copying :

- Discontiguous portions of a geometry cannot be copied.
- Snap is required in coincident placement.
- Coincidence can be turned on or off while a geometry is currently
  being digitized.
- You can only digitize coincident to geometries that are locatable.
- The portion of the polygon copied is from the last point to the
  current point via the shortest distance if **CoincidentDirection** is
  set to *gmgpsShortest*. Otherwise, this method copies the longest
  portion of the geometry from the last point to the current point.
- A straight line will be returned if the user tries to copy an
  unsupported geometry.
