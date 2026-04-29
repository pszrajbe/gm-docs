# Rotation (SymbolStyle) Property

### Description

The **Rotation (SymbolStyle)** property specifies the rotation to apply
to the object as a part of the style definition. The Behavior Type is
Constant or Dynamic, the Node Location is Leaf node, the Animation is
Standard and Ramped, and the default value is 0.

### DataType

Double

### Remarks

The value must be in the range of -360 to 360 degrees. Note that
positive rotation is counterclockwise from the positive X axis.

For 3D styles, this property is only supported when the **3DObject**
property is an empty string and the **Orientation** property is set to
*gmgroOrientationFlat*.
