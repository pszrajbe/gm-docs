# PlaceCartographicGrid Method

### Description

The **PlaceCartographicGrid** method lets you place a cartographic grid
to be associated with an existing layout window map SmartFrame.

### Syntax

object.**PlaceCartographicGrid(*MapFrame*)**

### Elements

**object**

Required. The **LayoutWindowPlacementService** object.

**MapFrame**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The existing map SmartFrame object that has
Style.Name of "GMLayoutMapview"; attribute set "Geomedia" with attribute
"MonikerString". The map window used to place the map frame must exist.

### Remarks

Prerequisite is a call to **LoadCartographicGridDefinition**. All of the
arguments are input only. The output of the method is the cartographic
grid placed in the active sheet.
