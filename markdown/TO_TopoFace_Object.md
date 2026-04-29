# TopoFace Object

### Description

The **TopoFace** object is the result produced by the **GetFace** method
of the **TopoSystem** object, as well as other properties and methods in
the topology platform. This object returns information about the face
and its relationships with other topological primitives.

There is a special unbounded face representing the "plane" in which a
**TopoSystem** resides, which is an intrinsic part of any
**TopoSystem**. It has the following characteristics:

- ID = 0 (zero)
- Exterior = NULL
- Holes = the collection of the exterior contours of the union of all
  bounded faces
- It is not included in the **TopoSystem.FaceCount**

### Remarks
