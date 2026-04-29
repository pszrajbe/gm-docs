# SequencePositionAtEnd Property

### Description

The **SequencePositionAtEnd** property defines the distance within the
sequence at which the end of the line falls. This implies that the
sequence will be resized to force the proper positioning of the sequence
at the end of the line.

### DataType

Double

### Remarks

The SequencePositionAtEnd value must be in the range of 0 to the
SequenceLength. If the value is less than 0, it will default to 0. If
the value is greater than the total sequence length, it will default to
0. If the property is Nothing or Null, it will default to 0. The
distance is in paper or device units depending on the value of the
UnitType property. This property only applies if the ResizingType
property is set to be resizable.
