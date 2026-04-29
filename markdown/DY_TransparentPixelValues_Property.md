# TransparentPixelValues Property

### Description

The **TransparentPixelValues** property sets or gets the string of
transparent pixel values for 8-bit color index and greyscale images that
are associated with the legend entry. The Behavior Type is Constant or
Dynamic, the Node Location is Leaf node, the Animation is None, and the
default value is NULL.

### DataType

String

### Remarks

The valid range is from 0 (black) to 255 (white). Multiple values in the
allowable range can be specified if they are separated by commas. Ranges
of values in the allowable range can be specified if the lower value is
separated from the higher value by a hyphen '-' (for example,
'0-5,100,105,250-255' specifies a small range around black and white to
be transparent as well as pixel values 100 and 105).

This property is not supported when used for 3D styles.
