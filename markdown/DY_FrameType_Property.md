# FrameType Property

### Description

The **FrameType** property lets you frame an object with an area
geometry of one of two types. The Behavior Type is Constant or Dynamic,
the Node Location is Leaf node, the Animation is Standard, and the
default value is *gmgroFrameTypeNone*.

### DataType

Long

### Remarks

If no frame type is supplied, no frame is put around the object. If a
frame type is supplied, it needs to be one of the following types:

- *gmgroFrameTypeNone* = 0 - No frame
- *gmgroFrameTypeRectangular* = 1 - Rectangular frame
- *gmgroFrameTypeRounded* = 2 - Rectangular frame with rounded corners.

The non-orthogonal MBR of the rendered item should fit in the frame.
Also note that the frame rotates with the text object.

For 3D styles, this property is not supported and will be ignored.
