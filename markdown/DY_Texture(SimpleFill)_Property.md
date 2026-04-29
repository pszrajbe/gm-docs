# Texture (SimpleFill) Property

### Description

The **Texture (SimpleFill)** property specifies the file name of the
texture to be used for the top/bottom of extruded features or fill
region. The value of the **Texture** property is a String and specifies
the file name of a bitmap to be used for the texture. The Behavior Type
is Constant or Dynamic, the Node Location is Leaf node, the Animation is
None, and the default value is an empty string (denotes default use of
standard color properties).

### DataType

String

### Remarks

The range of values for the property is 0-100, where 0 is the default
(completely opaque).

For 3D styles, assignment of a **Texture** property value overrides the
use of the **Color** property. For 2D styles, this property is not
supported and will be ignored.
