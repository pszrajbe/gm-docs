# GeometryEditService Object

### Description

The **GeometryEditService** object provides automation for modifying a
geometry object. Modifications include adding and deleting vertices,
moving the geometry, and rotating the geometry. Furthermore, keypoints
can be individually selected and can be rendered with a specified style.

Methods for the **GeometryEditService** object provide the following
controls and information:

- Add geometry objects to and remove geometry objects from the
  **GeometryEditService** object
- Add and remove vertices to geometry objects.
- Test editing actions (such as inserting a point) as valid actions to
  be performed on the current geometry.
- Return a geometry object from the **GeometryEditService** object.
- Move or rotate a geometry object.
- Select and deselect specific geometry keypoints or all geometry
  keypoints.
- Specify display styles for keypoints.
- Assign a temporary point to dynamically display the geometry during a
  move or rotation.

Properties for the **GeometryEditService** object provide the following
information and controls:

- Assign a Map View to the **GeometryEditService** object.
- Return a count of all geometry objects appended to the
  **GeometryEditService** object.
- Specify the treatment of the Z value during edit operations.

### Remarks

A **GMMapview** object must be assigned to the **MapView** property
before any of the other properties and methods can be called. Otherwise,
an error results.

**Moving a geometry object**

The **GeometryEditService** object provides automation for moving one or
more vertices of a geometry object or for moving the entire geometry
object. Moving the object is done as follows:

1.  Append the geometry object to the **GeometryEditService** object.
2.  Use the **SelectKeyPoint** method to select one or more vertices to
    move. To move the entire geometry, use the **SelectAllKeyPoints**
    method.
3.  Initiate the move with the **BeginMove** method. This method
    requires a **Point** object as the start point.
4.  To dynamically view the geometry as it is moved, use the **Move**
    method. Typically, this method can be called in response to the
    **MouseMove** event.
5.  Use the **EndMove** method to complete the move or the
    **CancelMove** method to cancel the move.

**Rotating a geometry object**

The **GeometryEditService** object provides automation for rotating a
geometry object. Rotating the object is done as follows:

1.  Append the geometry object to the **GeometryEditService** object.
2.  Use the **SelectAllKeyPoints** method to select all geometry
    vertices.
3.  Initiate the move with the **BeginRotate** method. This method
    requires two **Point** objects.
4.  To dynamically view the geometry as it is rotated, use the
    **Rotate** method. Typically, this method can be called in response
    to the **MouseMove** event.
5.  Use the **EndRotate** method to complete the rotation or the
    **CancelRotate** method to cancel the rotation.
