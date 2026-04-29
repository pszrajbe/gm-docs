# TopoSystem Object

### Description

The **TopoSystem** object is a collection of topological primitives:
edges, nodes, and faces. It also contains information about spatial
relations between topological primitives and input geometries, features,
and groups.

#### Spatial Relations

Each topological primitive can be thought of as a spatial object having
an interior, a boundary, and an exterior. The boundary consists of
points or lines that separate the interior from the exterior. The
meanings of interior, boundary, and exterior are as follows for each
type of topological primitive:

- Face --- The boundary of a face is the line that describes its
  perimeter. The interior consists of points that are in the face but
  not on its boundary. The exterior consists of those points that are
  neither in the face nor on its boundary.
- Edge --- The boundary of an edge is its two endpoints. The interior
  consists of points that are on the edge but not on its boundary (at
  its endpoints). The exterior consists of those points that are neither
  on the edge nor on its boundary (at its endpoints).
- Node --- The boundary of a node is empty. The interior of a node is
  itself. The exterior consists of those points that are not in the
  interior (on the node).

Given that an object A has three components---a boundary, Ab; an
interior, Ai; and an exterior, Ae---any pair of objects will have nine
possible interactions between their components. Pairs of components will
have an empty (0) or a non-empty (1) set intersection. The set of
interactions between two geometries is represented by a
nine-intersection matrix that specifies which pairs of components
intersect and which do not.

![](TO_00000000.gif){border="0" width="304" height="75"}

![](topo_table.gif){border="0" vspace="0" hspace="0"}

#### Topology Preserving Simplification

As previously mentioned, the input features in **TopoSystem** are
decomposed into topological primitives (nodes, edges, and faces). The
spatial relations between input features are expressed as topological
relations; that is, every node, edge, and face can belong to one or more
input features. The presence of the excessive topological data
structures provides an opportunity for very easy and efficient
simplification of the underlying geometrical representation. Polylines
that represent the edges can be simplified independently. Each edge is
incident to 2 nodes (start/end) and 2 faces (left/right). Start and end
points of each polyline must be preserved, and topological primitives
incident to left and right faces must be considered the simplification
constraints. Left constraints must remain from the left side of the
simplified polyline, and right constraints must remain from the right
side.

A version of the classical recursive vertex filtration algorithm
proposed by Douglas and Peucker is adopted for topology preserving
simplification. The Douglas-Peucker algorithm does not introduce new
points; it just tries to filter out some internal vertices while
checking that the simplified polyline is within a specified tolerance
from the input polyline. It starts with an attempt to discard all
internal vertices, and connect the end points by a line segment
(shortcut). If such simplification does not satisfy the required
conditions, the algorithm divides the polyline by the furthest point
from the shortcut and applies itself to each of the subpolylines.

The shortcut validation procedure is extended to exclude
self-intersections and violations of other simplification constraints
imposed by the requirement to preserve all original topological
relations.
