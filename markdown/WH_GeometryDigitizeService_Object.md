# GeometryDigitizeService Object

### Description

The **GeometryDigitizeService** object provides automation for viewing
geometry objects that are not currently stored in the database. This
automation can be used to view feature geometry as it is constructed
before committing the feature to the database. It is also used to view
temporary geometry features that are not to be stored (such as fences
used in defining a zoom area).

Methods for the **GeometryDigitizeService** object provide the following
controls and information:

- Add geometry objects to and remove geometry objects from the
  **GeometryDigitizeService** object.
- Add and remove **Point** objects that define geometries appended to
  the **GeometryDigitizeService** object.
- Test if geometries are completeness and validity.
- Return a geometry object from the **GeometryDigitizeService** object.
- Assign a temporary point to a geometry object.
- Set and get the digitize mode.
- Add and remove other Map Views to the service.

Properties for the **GeometryDigitizeService** object provide the
following information and controls:

- Assign a Map View to the **GeometryDigitizeService** object.
- Return a count of all geometry objects appended to the
  **GeometryDigitizeService** object.

### Remarks

A **GMMapview** object must be assigned to the **MapView** property
before any of the other properties and methods can be called. Otherwise,
an error results.

Typically, an undefined geometry object and the first point of the
geometry object are appended to the **GeometryDigitizeService** object
before the object is rendered. An undefined geometry object in this
instance is a geometry object without its points set (and property
values, such as height, that are derived from the points).

After appending the undefined geometry object and the first point, the
**DynamicPoint** method can be called to view the geometry. This method
displays the geometry as it would appear if the temporary point were
assigned to the geometry object. Typically, this method is used in a
**MouseMove** event to change the temporary point coordinates as the
mouse moves. This results in the geometry following the mouse cursor.

When the location of the next desired point is reached, the
**AppendPoint** method can be used to add the point to the geometry. The
**DynamicPoint** and **AppendPoint** methods can be used repeatedly
until the required number of points have been selected. The
**IsGeometryComplete** and the **IsGeometryValid** methods can be used
to determine if additional points are required to define the geometry.
The number of points required or allowed and the verification method
used to make this determination depend on the geometry object.
