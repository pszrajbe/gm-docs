# LayoutWindowPlacementService

The [LayoutWindowPlacementService]{style="font-weight: bold;"} object
provides an automated service to facilitate legend
placement[.]{style="margin-top: 0; margin-bottom: 0;"}

[Typelib:]{style="font-weight: bold;"}
PDBPipe   [ProgID:]{style="font-weight: bold;"} n/a

::: {align="left"}
+-----------------------+-----------------------+-----------------------+
| Properties:           |                       |                       |
+-----------------------+-----------------------+-----------------------+
| NeatlineExtentType    | Long                  | r                     |
+-----------------------+-----------------------+-----------------------+
| NeatlineLowerRight    | Pbasic.Point          | r/w                   |
+-----------------------+-----------------------+-----------------------+
| NeatlineUpperLeft     | Pbasic.Point          | r/w                   |
+-----------------------+-----------------------+-----------------------+
:::

 

+-----------------------------------+-----------------------------------+
| **Methods:**                      |                                   |
+-----------------------------------+-----------------------------------+
| LoadCartographicGridDefinition    | \[in\] Object LayoutView,\        |
|                                   | \[in\] String XMLName             |
+-----------------------------------+-----------------------------------+
| PlaceCartographicGrid             | \[in\] Object MapFrame            |
+-----------------------------------+-----------------------------------+
| PlaceLegend                       | \[in\] Object LayoutView,\        |
|                                   | \[in\] Object MapFrame,\          |
|                                   | \[in\] Object OutputSheet,\       |
|                                   | \[in\] Double PositionOnSheetX,\  |
|                                   | \[in\] Double PositionOnSheetY    |
+-----------------------------------+-----------------------------------+

 
