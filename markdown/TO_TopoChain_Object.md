# TopoChain Object

### Description

The **TopoChain** provides an interface to the ordered sequence of
directed edges that correspond to a maximal continuous component of an
input geometry. The **TopoChain** is the result produced by the
**TopoSystem** method **GetChain** and the **TopoEdge** method
**GetChain**. This object exposes information about how \"a feature\"
(more precisely, a particular continuous linear component of it) follows
along topological edges. A **TopoChain** may be formed from any of the
following geometry inputs:

- Point geometry
- Oriented point geometry
- Arc geometry that is not a part of a composite polyline or composite
  polygon
- Line geometry that is not a part of a composite polyline or composite
  polygon
- Polyline geometry that is not a part of a composite polyline or
  composite polygon
- Rectangle geometry
- Polygon geometry
- Composite polyline geometry that is not a part of another composite
  polyline/polygon
- Composite polygon that is not a part of another composite polygon
- Exterior of a boundary geometry (note that it is also one of the
  above)
- Hole of a boundary geometry (note that it is also one of the above)

No **TopoChain** object corresponds to a geometry collection; there is a
**TopoChain** for each of its members that are not collections or
boundary geometry themselves. Also, no **TopoChain** is associated with
a **BoundaryGeometry**.
