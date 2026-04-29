# LegendViewPosition Property

### Description

The **LegendViewPosition** property specifies the position of the map
legend view control within the **MapWindow**.

### Syntax

object.**LegendViewPosition**

### Elements

**object**

Required. The **MapWindow** object.

### DataType

Read-Write LegendViewPositionConstants

### Remarks

The valid values of this property are as follows:\

- *gmmwLegendViewPositionFloating* = 0
- *gmmwLegendViewPositionLeft* = 1
- *gmmwLegendViewPositionRight* = 2

which indicate that the map legend is floating, docked on the left side
of the map window, or docked on the right side of the map window,
respectively.

The default value of this property is *gmmwLegendViewPositionLeft*.
