# AddGeometryByVertices Method

### Description

The **AddGeometryByVertices** method converts a given list of vertices
into the internal representation and appends it to the current feature.

### Syntax

object.**AddGeometryByVertices(*num_verts, vertices*)**

### Elements

**object**

Required. The **TopoFactory** object.

**num_verts**

***I/O***: Input ***R/O***: Required ***DataType***: long\

**Description**: The number of 3D vertices that form the geometry, not
the number of entries in the vertices list.

**vertices**

***I/O***: Input ***R/O***: **** Required ***DataType***: **** VARIANT\

**Description:** A SAFEARRAY of doubles in the form of x1, y1, z1, x2,
y2, z2, \...

### Remarks

Interpretation of Vertices:

- Only *num_verts* triplets are taken into account.
- If only 1 vertex is entered, x1,y1,z1, then it is a point.
- If more than 1 vertex is entered and no triplets matching the first
  triplet were found, then it is a polyline.
- If more than 1 vertex is entered and a triplet matching the first
  triplet is found, then it is a polygon. If the polygon has holes, then
  each hole must close and come after the exterior boundary in the
  *vertices* list. If remaining triplets do not form one or more closed
  sequences then an exception is thrown.
