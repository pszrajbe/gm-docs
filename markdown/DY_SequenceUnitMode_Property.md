# SequenceUnitMode Property

### Description

The **SequenceUnitMode** property specifies how the **CustomSequence**
and **SequenceType** properties are interpreted internally. Either the
sequence is interpreted as a absolute value (true distance) or a
relative value based on the width of the style. The Behavior Type is
Constant or Dynamic, the Node Location is Leaf node, the Animation is
Standard, and the default value is
*gmgroSequenceUnitModeFixedToUnitType*.

### DataType

Long

### Remarks

The possible values for the **SequenceUnitMode** property are as
follows:

- *gmgroSequenceUnitModeFixedToUnitType* = 1 - Specifies that the
  **CustomSequence** and **SequenceType** values are in the units
  defined by the **UnitType** property.
- *gmgroSequenceUnitModeProportionalToWidth* = 2 - Specifies that the
  **CustomSequence** and **SequenceType** values are in units relative
  to the **Width** property of the style. If the **Width** property were
  set to 3 millimeters, for example, a sequence value of 1 would be 3
  millimeters long.

If the **SequenceUnitMode** is changed, the predefined **SequenceType**
values are re-interpreted, but the custom values are not adjusted.

For 3D styles, this property is not supported and will be ignored.
