# SmartLocateService Object

### Description

The **SmartLocateService** object contains methods and properties for
locating objects within specified geometric regions. These regions can
be within or intersecting a closed geometric object (such as a
rectangle). They can also be within or intersecting a circle with a
radius that is a specified number of pixels from a locate point.

The **SmartLocateService** object has one method. This method behaves in
one of the following ways:

- Locate objects within or intersecting a specified radius (specified in
  pixels) from a given locate point. The locate point is specified in
  world coordinates.
- Locate objects within or intersecting a closed geometric region (a
  fence).

Properties for the **SmartLocateService** object provide the following
controls:

- Set or return the length (in pixels) of the radius used to locate
  objects by point.
- Set or return the mode (contained within or intersecting) to apply to
  the locate operation when locating objects with a closed geometric
  object.

### Remarks

The **Locate** method places objects into the
**LocatedObjectsCollection** object. These objects are GMObjects and can
be added to a collection object.
