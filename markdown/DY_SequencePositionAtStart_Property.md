# SequencePositionAtStart Property

### Description

The **SequencePositionAtStart** property defines the position within the
sequence at which the start of the line falls.

### DataType

Double

### Remarks

The SequencePositionAtStart value must be in the range of 0 to
SequenceLength. If the value is less than 0, it will default to 0. If
the value is greater than the total sequence length, it will default to
0. If the property is Nothing or Null, it will default to 0. The
distance is in paper or device units depending on the value of the
UnitType property
