# PlaceLegend Method

### Description

The **PlaceLegend** method allows the user to place a legend to be
associated with an existing layout window map SmartFrame.

Note: This method places a version 5.1-style legend.

### Syntax

object.**PlaceLegend(*LayoutView, MapFrame, OutputSheet,
PositionOnSheetX, PositionOnSheetY*)**

### Elements

**object**

Required. The **LayoutWindowPlacementService** object.

**LayoutView**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** LayoutView object

**MapFrame**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The existing map smartframe object that has
Style.Name of \"GMLayoutMapview\"; attribute set \"Geomedia\" with
attribute \"MonikerString\". The map window used to place the map frame
must exist.

**OutputSheet**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** Sheet object in which the legend should be placed.

**PositionOnSheetX**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Double value that defines the horizontal portion of
the position at which the lower-left corner of the legend should be
placed.

**PositionOnSheetY**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Double value that defines the vertical portion of the
position at which the lower-left corner of the legend should be placed.

### Remarks

The output of the method is the version 5.1-style legend that is placed
in the sheet, and a status is returned from the method.
