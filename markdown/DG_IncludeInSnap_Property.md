# IncludeInSnap Property

### Description

The **IncludeInSnap** property defines a collection of geometries that
can receive a snap action.

### Syntax

object.**IncludeInSnap**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Write-only Collection

### Remarks

Normally the **GeometryPlacementService** snapos to all locatable
objects on the current mapview. However, sometimes it is necessary to
snap to objects that are not currently "locatable". For example, the
geometry currently being digitized is not yet in the database. Therefore
it can not be located. By adding the current geometry to the collection
defined by the **IncludeInSnap** property, the current geometry can snap
to itself.
