# NextEdge Property

### Description

The **NextEdge** property returns the next edge in sequence around the
node, if called by **TopoNode**, or the next edge in the ring, if called
by **TopoRing**.

### Syntax

object.**NextEdge**

### Elements

**object**

Required. The **TopoNode** or **TopoRing** object.

### DataType

Read-only **TopoEdge**\*

### Remarks

Use the **ResetNextEdge** method at first to receive the first edge.

If called by **TopoNode**:

The first edge returned is that edge on the ring which has its topmost
vertex on the Y axis (leftmost on the X axis in case of a tie). Each
subsequent edge is returned in clockwise order around the node. After
the last edge of the node has been accessed, a NULL is returned. All
edges connected to this node are returned, with the direction of each
returned edge being outward from the node (i.e., the node is always the
**StartNode** of the edge). If necessary, an edge will be reversed so
that it can be returned in this manner.

If called by **TopoRing**:

For a ring returned from a **TopoFace** (either an exterior or a hole),
the first edge returned is that edge on the ring which has its topmost
vertex on the Y axis (leftmost on the X axis in case of a tie).

For a ring returned from a **TopoEdge** (either the left or right ring),
the first edge returned is that edge which follows the current edge in
the standard edge order.

In either case, each subsequent edge is returned in clockwise order for
the Exterior of a **TopoFace**, or in counterclockwise order for the
Holes in a face.

After the last edge of the ring has been accessed, a NULL is returned.
The direction of each returned edge matches the direction of the trace
of the ring.
