# LineBoundaryOptions (SimpleLine) Property

### Description

The **LineBoundaryOptions (SimpleLine)** property specifies any
additional drawing options to use when drawing linear or boundary
features in a 3D map window. The Behavior Type is Constant or Dynamic,
the Node Location is Leaf node, the Animation is None, and the default
value is *gmgroLineBoundaryOptionsNone*.

### DataType

Long

### Remarks

The line boundary options values are:

- *gmgroLineBoundaryOptionsNone* = 0 -- Line/Boundary options are
  unselected; this property value is used for either linear or boundary
  styles
- *gmgroLineBoundaryOptionsUseLineDiameter* = 1 -- Use diameter value
  for line placement when creating 3D linear features; this property
  value is only used for linear styles
- *gmgroLineBoundaryOptionsExtrude* = 2 -- Extrusion should be applied
  for a given feature style definition (for example, building features)
  using the shape of the feature footprint or geometry; the height of
  the extrusion will be specified by the ExtrusionHeight property; this
  property value is only used for boundary styles
- *gmgroLineBoundaryOptionsReplaceWith3DObject* = 3 -- Use 3D model in
  place of 2D geometry; this property value is only used for boundary
  styles
- *gmgroLineBoundaryOptionsIgnoreWidth* = 4 -- Ignore the Width property
  and use a minumum (1 pixel) line width for featues in a 3D map window
  (to improve drawing performance); this property value is used for
  either linear or boundary styles

For 2D styles, this property is not supported and will be ignored.
