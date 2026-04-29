# Spacing (HatchFillStyle) Property

### Description

The **Spacing (HatchFillStyle)** property specifies a distance that is
used to define the space between hatch lines. The distance value is
measured from the center of one line to the center of the next line. The
distance value cannot allow linear hatches to overlap. The Behavior Type
is Constant or Dynamic, the Node Location is Leaf node, the Animation is
Standard and Ramped, and the default value is 0.0.

### DataType

Double

### Remarks

The distance is in paper or device units, depending on the value of the
**UnitType** property. The spacing is a positive value.

For 3D styles, this property is not supported and will be ignored.
