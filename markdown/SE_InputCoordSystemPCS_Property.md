# InputCoordSystem Property

### Description

The **InputCoordSystem** property specifies the coordinate system of the
input map display.

### Syntax

object.**InputCoordSystem**

### Elements

**object**

Required. The **PublishToCanvasService** object.

### DataType

Read-write IDispatch

### Remarks

This property is used by the service to set coordinate system
transformations for rendering. This coordinate system is also passed to
the canvas, to perform the coordinates transformation in the canvas (if
required).

This property is required.
