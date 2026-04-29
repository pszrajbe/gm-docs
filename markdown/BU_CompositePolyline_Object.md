# CompositePolylineGeometry Object

### Description

The **CompositePolylineGeometry** object is a collection of geometry
objects. This composite geometry is similar to the
**GeometryCollection** object except that the geometry items in the
collection must form a single continuous linear geometry.

Like the **GeometryCollection** object, the
**CompositePolylineGeometry** object has one property. This property
returns a count of all geometry objects that comprise the collection.
Methods for the **CompositePolylineGeometry** object provide the
following controls:

- Add geometry objects to the **CompositePolylineGeometry** object.
- Remove geometry objects from the **CompositePolylineGeometry** object.
- Return a pointer to a geometry object owned by the
  **CompositePolylineGeometry** object.

### Remarks

The **CompositePolylineGeometry** object can only contain geometry
objects which are linear. The last point of any item must be the same as
the first point of the item immediately following it in the collection.
