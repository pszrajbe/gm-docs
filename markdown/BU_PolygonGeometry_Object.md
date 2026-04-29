# PolygonGeometry Object

### Description

The **PolygonGeometry** object is a collection of points comprising a
closed, non-intersecting shape. The collection of points is a **Points**
object and is automatically created when the **PolygonGeometry** is
created. It is stored in the **PolygonGeometry**.**Points** property.

Initially, **PolygonGeometry** object has no members. **Point** objects
are created apart from the **PolygonGeometry** object and then added to
the **PolygonGeometry**.**Points** collection by using the
**PolygonGeometry**.**Points**.**Add** method.

**Note**: A **PolygonGeometry** must be closed by making the first and
last points the same.

### Remarks

See the [**Points**](BU_Points_Object.htm) object for details on
handling **Point** objects in the **Points** collection.
