# Source (PictureStyle) Property

### Description

The **Source (PictureStyle)** property specifies what item is to be
drawn. The value of the **Source** property can be a string. The string
for the **Source** property is assumed to be the full path and name of a
picture file. The Behavior Type is Constant or Dynamic, the Node
Location is Leaf node, the Animation is Standard, and the default value
is an empty string.

### DataType

String

### Remarks

You can construct a picture style from a variety of file types
(Microsoft supported) including BMP, ICON, GIF, JPEG, Exif, PNG, TIFF,
WMF, and EMF. The **Source** property may also be an object rather than
a string. This is for internal use only and as such should be treated as
being unset or an empty string. Do not consider this condition as an
error.

This property is supported when used for either 2D or 3D styles.
