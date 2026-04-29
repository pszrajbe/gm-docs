# GeometryPlacementService Object

### Description

The **GeometryPlacementService** object provides automation to assist in
interactively placing geometry. The service is a value added wrapper
around several other services. It simplifies writing interactive
digitizing commands by encapsulating much of the work involved with
digitizing geometry.

The service handles geometry object creation, display of the geometry as
it is placed, dynamic \"rubber-banding\" display, snapping to existing
geometry, snapping to raster backdrops, auto panning, angular
digitization, coincident digitization, geometry continuation, data
validation, and combining of multiple geometries into collections.

### Remarks

The **GeometryPlacementService** provides the following capabilities:

- Digitization using Coincident placement.
- Lets you set Orthogonal digitization parameters.
- Lets multiple digitization PlacementModes be combined.
- Lets you set Snap information.
- Lets you set Symbology information.
- Multiple copies of the GeometryPlacementService can run
  simultaneously.
- Can place a vertex perpendicular to another feature.
- Can place a vertex perpendicular from another feature.
- Can constrain placement to a user-specified angle.
- Can place vertex at distance along a feature.
- Can select existing features when digitizing.
- Can place by azimuth/bearing.
- Can place a line tangent to an arc and place an arc tangent to a line
  or an arc.
- Can insert an orthogonal feature.
- Can place lines and arcs with a specific length.
- Can place arcs with the arc parameters being returned or place arcs by
  specifying an arc parameter or a combination of arc parameters. Arc
  parameters to be passed out or specified include: radius, sweep angle,
  chord length, arc length, start radial, start tangent, and chord
  direction.
- Provides a placement mode that allows an arc to be placed by
  specifying arc center, start point, and sweep angle.
- Provides two placement modes that allow an arc to be placed by either
  specifying the start point, end point, and a point on the arc, or
  specifying the start point, a point on the arc, and the end point.
- Provides a placement mode that allows you to insert 2-point polylines
  without having to be informed when to end the lines.
- Provides a placement mode that allows you to insert consecutive
  2-point polylines where each end point of a 2-point polyline becomes
  the start point of the next 2-point polyline.
- Can insert a feature by rectangle (block shape).
