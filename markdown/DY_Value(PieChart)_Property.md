# Value (Pie Chart) Property

### Description

The **Value\[0..N-1\]** property specifies the numerical value
represented by the pie slice. The sum of all Value(s) will be the total
value of the pie chart. The Behavior Type is Constant or Dynamic, the
Node Location is Leaf node, the Animation is Standard and Ramped, and
the default value is Value0 = 500; Value1 = 1000; Value2 = 750.

### DataType

variant (Number)

### Remarks

This value should always be greater than zero. The index on the end of
the property is used to ensure that Value and Color all correspond to
the correct pie slice.
