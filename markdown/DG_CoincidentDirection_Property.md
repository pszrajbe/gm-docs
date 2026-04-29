# CoincidentDirection Property

### Description

The **CoincidentDirection** property specifies the direction to copy
when collecting coincident points on a polygon.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**CoincidentDirection**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Read-Write Long

### Remarks

CoincidentDirection defaults to *gmgpsShortest*.

Notes on Coincident copying :

- Discontiguous portions of a geometry cannot be copied.
- Snap is required in coincident placement.
- Coincidence can be turned on or off while a geometry is currently
  being digitized.
- You can only digitize coincident to geometries that are locatable.
- The portion of the polygon copied is from the last point to the
  current point via the shortest distance if **CoincidentDirection**
  property is set to *gmgpsShortest*. Otherwise, this method copies the
  longest portion of the geometry from the last point to the current
  point.
- A straight line is returned, an attempt is made to copy an unsupported
  geometry.
