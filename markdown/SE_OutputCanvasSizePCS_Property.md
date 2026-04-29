# OutputCanvasSize Property

### Description

The **OutputCanvasSize** property specifies the canvas size (XLow, YLow,
XHigh, and YHigh).

### Syntax

object.**OutputCanvasSize**

### Elements

**object**

Required. The **PublishToCanvasService** object.

### DataType

Read-write Variant (VT_ARRAY \| VT_I4)

### Remarks

The range is in canvas coordinates (pixel units) that specifies the
upper-left and lower-right corners of the desired map display. The
publish service sets the coordinate system transformations for rendering
that are used to convert the geometries to fit in this range (depending
on the units of resolution of the input coordinate system).

If the target canvas units are world units (for example, for kml), the
canvas itself has to apply the reverse transformations to get the actual
geometries in the world coordinates.

This is a required property.
