# InputRange Property

### Description

The **InputRange** property specifies the geographic range (XLow, YLow,
XHigh, and YHigh) of the map data to be published.

### Syntax

object.**InputRange**

### Elements

**object**

Required. The **PublishToCanvasService** object.

### DataType

Read-write Variant (VT_ARRAY \| VT_R8)

### Remarks

The range is in world coordinates and spans from the lower-left to the
upper-right of the desired display.

This is an optional property. If this property is not set, the full
geographic extent of the data will be published.
