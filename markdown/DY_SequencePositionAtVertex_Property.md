# SequencePositionAtVertex Property

### Description

The **SequencePositionAtVertex** property defines the distance within
the sequence at which a vertex will fall. This position is only used
when the vertex angle is greater than the angle defined in the
VertexAngle property.

### DataType

Double

### Remarks

The SequencePositionAtVertex value must be in the range of 0 to the
total length of the sequence. If the value is less than 0, it will
default to 0. If the value is greater than the total sequence length, it
will default to 0. If the VertexPosition is NULL or Nothing, it will
default to 0. This property only applies if the ResizingType property is
set to be resizable. The distance is in paper or device units depending
on the value of the UnitType property.
