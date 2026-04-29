# Selected Property

### Description

The **StyleScaling** property indicates how the style will be drawn
relative to the device and relative to the nominal map scale and display
scale. When a style is drawn, if it is in Paper mode, the style\'s
distance/size values change as the user zooms in/out on the paper (this
is based on a relationship between the display scale and the nominal map
scale). If it is in View mode, the style properties remain constant
(same size as you zoom in/out).

### Syntax

object.**StyleScaling**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Write StyleScalingConstants

### Remarks

The supported values for this are:

- *gmleStyleScalingPaper* - 1
- *gmleStyleScalingView* - 3
