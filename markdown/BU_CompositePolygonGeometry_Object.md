# CompositePolygonGeometry Object

### Description

The **CompositePolygonGeometry** object is a collection of geometry
objects. This composite geometry is similar to the
**GeometryCollection** object except that the geometry items in the
collection must form a single continuous closed geometry.

Like the **GeometryCollection** object, the **CompositePolygonGeometry**
object has one property. This property returns a count of all geometry
objects that comprise the collection. Methods for the
**CompositePolygonGeometry** object provide the following controls:

- Add geometry objects to the **CompositePolygonGeometry** object.
- Remove geometry objects from the **CompositePolygonGeometry** object.
- Return a pointer to a geometry object owned by the
  **CompositePolygonGeometry** object.

### Remarks

The **CompositePolygonGeometry** object can only contain geometry
objects which are linear. The last point of any item must be the same as
the first point of the item immediately following it in the collection.
In addition, the last point of the last item must be the same as the
first point of the first item in the collection.
