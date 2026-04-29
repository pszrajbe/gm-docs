# AutoPanService

[AutoPanService ]{style="font-weight: bold;"}enables panning in the map
view.

[Typelib: ]{style="font-weight: bold;"}PService   [ProgID:
]{style="font-weight: bold;"}GMService.AutoPanService

+-----------------------------------------------+---------------+-----+
| Properties:                                   |               |     |
+-----------------------------------------------+---------------+-----+
| AutomaticStepResponseFactor                   | Double        | r/w |
+-----------------------------------------------+---------------+-----+
| AutomaticStepSizeMode                         | Boolean       | r/w |
+-----------------------------------------------+---------------+-----+
| AutoPanStepSize                               | Double        | r/w |
+-----------------------------------------------+---------------+-----+
| AutoPanZoneDisplayStyle                       | Object        | r/w |
+-----------------------------------------------+---------------+-----+
| AutoPanZoneSize                               | Double        | r/w |
+-----------------------------------------------+---------------+-----+
| ResamplingInterval                            | Integer       | r/w |
+-----------------------------------------------+---------------+-----+

 

+-------------------------------+---------------+
| Methods:                      |               |
+-------------------------------+---------------+
| AutoPan                       | \[in\] Object |
|                               | pMapView,\    |
|                               | \[in\] Long   |
|                               | WindowX,\     |
|                               | \[in\] Long   |
|                               | WindowY       |
+-------------------------------+---------------+
| DisplayAutoPanZone            | \[in\] Object |
|                               | pMapView,\    |
|                               | \[in\]        |
|                               | Boolean       |
|                               | DisplayToggle |
+-------------------------------+---------------+
| TimerExpired                  |               |
+-------------------------------+---------------+
