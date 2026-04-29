# GradientType (Gradient Fill) Property

### Description

The **GradientType (Gradient Fill)** property specifies how the gradient
fill will be applied to the area geometry. The Behavior Type is Constant
or Dynamic, the Node Location is Leaf node, the Animation is Standard,
and the default value is *groGradientTypeHorizontal*.

### DataType

Long

### Remarks

The possible values for the property are:

- *groGradientTypeHorizontal* = 0 -- Specifies that the brush changes
  its color gradually in the horizontal direction.
- *groGradientTypeVertical* = 1 -- Specifies that the brush changes its
  color gradually in the vertical direction.
- *groGradientTypeForwardDiagonal* = 2 -- Specifies that the brush
  changes its color gradually in a forward diagonal direction from the
  upper-left corner to the lower-right corner.
- *groGradientTypeBackwardDiagonal* = 3 -- Specifies that the brush
  changes its color gradually in a backward diagonal direction from the
  upper-right corner to the lower-left corner.
- *groGradientTypeAtAngle* = 4 -- Specifies that the brush changes its
  color gradually in a diagonal direction defined by the Rotation
  property.
- *groGradientTypeRectangula* = 5 -- Specifies that the brush is created
  from an orthogonal bounding rectangle of the path. The rectangle
  created, produces ray lines from its boundary to the center of the
  rectangle, and the original path cookie cuts the results. The rotation
  of the rectangle is defined by Rotation property.
- *groGradientTypeBestFitRectangle* = 6 -- Specifies that the brush is
  created from a best fitted rectangle of the path. The rectangle
  created, produces ray lines from its boundary to the center of the
  rectangle, and the original path cookie cuts the results.
- *groGradientTypeCircular* = 7 -- Specifies that the brush is created
  from the minimum radius bounding circle of the path. The circle
  created, produces ray lines from its boundary to the center of the
  circle, and the original path cookie cuts the results.
