# TopoFactory Object

### Description

The **TopoFactory** object accepts as input one or more groups of
feature geometries. It accepts these geometries either as GDO geometry
blobs (via the **AddGeometryBlob** method) or as sequences of vertices
(via the **AddGeometryByVertices** method). The geometries must be
organized into one or more features, each of which may contain any
number of geometries. Pairs of calls to **BeginInputFeature** and
**EndInputFeature** must delimit the calls to the **AddGeometry\***
methods.

Features must in turn be organized into one or more groups, each of
which may contain any number of features. Pairs of calls to
**BeginInputGroup** and **EndInputGroup** must delimit the calls to the
**BeginInputFeature** and **EndInputFeature** methods.

The **TopoFactory** object builds a **TopoSystem** object, i.e., it
finds topological primitives formed by the input data and calculates the
topological relations between them. Each **TopoSystem** object is
free-standing, i.e., it has no ongoing relationship with the
**TopoFactory** that generated it.

### Remarks

When input as GDO geometry blobs, each feature may consist of any
combination of any of the following geometries:

- **PointGeometry**
- OrientedPointGeometry
- LineGeometry
- PolylineGeometry
- ArcGeometry
- CompositePolylineGeometry
- PolygonGeometry
- CompositePolygonGeometry
- BoundaryGeometry
- GeometryCollection

RasterGeometry and **TextPointGeometry** blobs are not supported.

When input as sequences of vertices, a much smaller set of geometry
types is possible. Needs which are more complex than can be accommodated
by a stream of vertices must be handled through the creation of GDO
geometry blobs. Each feature may consist of any combination of only the
following geometries (using equivalent GDO geometry names):

**PointGeometry**

PolylineGeometry

PolygonGeometry

BoundaryGeometry
