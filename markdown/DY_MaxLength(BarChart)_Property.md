# MaxLength Property

### Description

The **MaxLength** property specifies the maximum height that a bar
element can grow. The Behavior Type is Constant or Dynamic, the Node
Location is Leaf node, the Animation is Standard and Ramped, and the
default value is 600.

### DataType

Double

### Remarks

The value must be greater than 0.The renderer automatically normalizes
each of the bar elements based upon their value and the MaxLength
property. The height of the bar element with the largest value is set
equal to the MaxLength property, while the height for the rest of the
bars is calculated using a percentage based upon that bar's value and
the MaxLength property.
