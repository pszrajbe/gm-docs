# Texture (HatchFillStyle) Property

### Description

The **Texture (HatchFillStyle)** property specifies the file name of the
texture to be used for the top/bottom of the extruded features or fill
region. The value of the **Texture** property is a string and specifies
the file name of a bitmap to be used for the texture. The Behavior Type
is Constant or Dynamic, the Node Location is Leaf node, the Animation is
None, and the default value is an empty string (denotes default use of
standard color properties).

### DataType

String

### Remarks

For 3D styles, assignment of a **Texture** property value overrides the
use of any other available color property. Note that color and
translucency values are derived from the first available line style. If
an appropriate line style cannot be determined, the color value defaults
to black and the translucency value defaults to 0. For 2D styles, this
property is not supported and will be ignored.
