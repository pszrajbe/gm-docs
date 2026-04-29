# PointPositions\[0...N-1\] Property

### Description

The **PointPositions\[0...N-1\]** The PointPositions property specifies
the distance from the start of the sequence where the points are placed.

### DataType

String

### Remarks

The PointPositions values must be in the range of 0 to less than
SequenceLength. If the value is less than 0, it will default to 0. If
the value is greater than or equal to the SequenceLength, then it will
default to 0. The style for the point positions is determined by the
PointStyle property with the same corresponding index. If the sequence
is resized, then the PointPositions are adjusted accordingly. The
distance is in paper or device units depending on the value of the
UnitType property.
