# DisplayMode Property

### Description

The **DisplayMode** property indicates whether the data in the input
recordset/geometry field is displayed, not displayed, or displayed by
scale.

### Syntax

object.**DisplayMode**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Write Long

### Remarks

The property does not have an effect on any of the legend entries
underneath it. For example, if the display mode property is turned off
for this legend entry, all sub-legend entries will be asked to draw. The
possible **DisplayMode** values indicate the following:

*gmlDisplayModeOn* - 1 - The item will be displayed.\

*gmlDisplayModeOff* - 2 - The item will not be displayed.\

*gmlDisplayModeByScale* - 3 - The item will be displayed when it is in
the proper display range as defined in the **SetDisplayScaleRange**
method.
