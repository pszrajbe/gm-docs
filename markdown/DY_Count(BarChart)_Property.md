# Count (Bar Chart) Property

### Description

The **Count** property specifies the number of bar elements contained in
the bar chart. The Behavior Type is Constant or Dynamic, the Node
Location is Leaf node, and the default value is 3.

### DataType

Long

### Remarks

The value must be greater than zero. Since the control for the renderer
will already know how many bar elements are contained in the bar chart,
it will be more efficient and easier to just pass this number to the
renderer instead of making the renderer "discover" how many bar elements
are contained in the bar chart.
