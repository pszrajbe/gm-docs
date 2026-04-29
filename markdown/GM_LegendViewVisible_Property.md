# LegendViewVisible Property

### Description

The **LegendViewVisible** property specifies whether or not the legend
view is visible. This is needed because the legend view control is
contained within a window to allow for docking in the map window. The
LegendView\'s **LegendVisible** property causes the control itself to
not be displayed, but it does not affect the window in which it is
contained.

### Syntax

object.**LegendViewVisible**

### Elements

**object**

Required. The **MapWindow** object.

### DataType

Read-Write Boolean

### Remarks

The default value of this property is True.
