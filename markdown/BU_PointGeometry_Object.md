# PointGeometry Object

### Description

The **PointGeometry** object consists of a single point. The point is
stored as a **Point** object in the **Origin** property. The coordinates
for the origin can be returned or modified through the X, Y, and Z
properties of the **Point** object.

For example, the following sets the **PointGeometry** object\'s X
coordinate to 1.

PointGeometry.Origin.X = 1

### Remarks

A **Point** is distinct from the **PointGeometry** in that the **Point**
object is an X, Y, Z position in space that describes higher
**Geometry** objects. This point can be a member of the **Points**
collection. As a members of the collection, **Point** objects describe
multiple positions in a **PolylineGeometry** object or a
**PolygonGeometry** object.

The **PointGeometry** object is a type of geometry object (as are
**LineGeometry**, **PolylineGeometry**, and **PolygonGeometry**
objects). This **PointGeometry** object can be a member of the
**GeometryCollection** object.
