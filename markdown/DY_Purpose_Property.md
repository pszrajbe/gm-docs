# Purpose Property

### Description

The **Purpose** property indicates the types of geometry that this style
knows how to draw. The Behavior Type is Constant, the Node Location is
Leaf node, the Animation is none, and the default value is 0. This
property is used by CustomRenderers.

### DataType

Long

### Remarks

The constant can be any binary combination of the following values:

- *gmgroPurposePoint* = 0x01
- *gmgroPurposeLine* = 0x02
- *gmgroPurposeFill* = 0x04
- *gmgroPurposeExteriorBoundary* = 0x08
- *gmgroPurposeInteriorBoundary* = 0x10
- *gmgroPurposeBoundary* = *gmgroPurposeExteriorBoundary* +
  *gmgroPurposeInteriorBoundary*
- *gmgroPurposeArea* = *gmgroPurposeBoundary* + *gmgroPurposeFill*
- *gmgroPurposeAnySpatial* = *gmgroPurposeArea* + *gmgroPurposeLine* +
  *gmgroPurposePoint*
- *gmgroPurposeText* = 0x20
- *gmgroPurposeCoverage* = 0x40
- *gmgroPurposeCollection* = 0x1000

If you want to define a linear custom renderer that should be used, for
example, for drawing an outer boundary and linear geometries, you would
specify a Purpose=0x0a.

If it has a value of 0, the feature is not drawn.

This property is supported when used for either 2D or 3D styles.
