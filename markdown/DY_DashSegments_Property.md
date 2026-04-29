# DashSegments\[0...N-1\] Property

### Description

The **DashSegments\[0...N-1\]** property defines a set of start and end
points creating segments for dashes

### DataType

String

### Remarks

A dash segment is defined by a pair of values where the first value must
be less than or equal to the second value. Note that if the first value
equals the second value, then a dot is the result. The length of a dash
is determined by second value minus first value. If multiple segments
overlap, then the segments will be merged into one segment. If the
segments are out of order (not continuous), then they will be reordered.
The first value of the pair of values defining a dash segment must be in
the range 0 to less than SequenceLength. The second value in the pair
must be within the range from first value to 2 \* SequenceLength. A dash
segment may extend beyond the SequenceLength. SequenceLength and dash
segments are used together to know how to piece consecutive renderings
of a sequence together into a seamless / continuous rendering along the
geometry. So a dash segment that goes beyond the SequenceLength means
that it will be a single dash segment across two sequences. The distance
is in paper or device units depending on the value of the UnitType
property.
