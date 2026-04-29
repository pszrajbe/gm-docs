# Count (Pie Chart) Property

### Description

The **Count** property specifies the number of pie slices contained in
the pie chart. The Behavior Type is Constant or Dynamic, the Node
Location is Leaf node, and the default value is 3.

### DataType

Long

### Remarks

The value must be greater than zero. Since the control for the renderer
will already know how many pie slices are contained in the pie chart, it
will be more efficient and easier to just pass this number to the
renderer instead of making the renderer "discover" how many pie slices
are contained in the pie chart.
