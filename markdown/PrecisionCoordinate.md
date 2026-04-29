# GMPrecisionCoordinate

[GMPrecisionCoordinate ]{style="font-weight: bold;"}is an OLE control
that displays the current [coordinates of the cursor in the
mapview. ]{style="margin-top: 0; margin-bottom: 0;"}

[Typelib: ]{style="font-weight: bold;"}PControl 
[ProgID:]{style="font-weight: bold;"} GMControl.GMPrecisionCoordinate

+-------------------------------------------+------------------+-----+
| [Properties:]{style="font-weight: bold;"} |                  |     |
+-------------------------------------------+------------------+-----+
| Enabled                                   | Boolean          | r/w |
+-------------------------------------------+------------------+-----+
| EventControl                              | Object           | r   |
+-------------------------------------------+------------------+-----+
| MapView                                   | Object           | r/w |
+-------------------------------------------+------------------+-----+
| MouseEventsToIgnore                       | Constant         | r/w |
+-------------------------------------------+------------------+-----+
| PreferenceSet                             | Object           | r/w |
+-------------------------------------------+------------------+-----+

 

+----------------------------------------+-------------+
| [Methods:]{style="font-weight: bold;"} |             |
+----------------------------------------+-------------+
| DisplayWorldPoint                      | \[in\]      |
|                                        | Double      |
|                                        | WorldX,\    |
|                                        | \[in\]      |
|                                        | Double      |
|                                        | WorldY,\    |
|                                        | \[in\]      |
|                                        | Double      |
|                                        | WorldZ      |
+----------------------------------------+-------------+
| EnterPoint                             | \[in\]      |
|                                        | String      |
|                                        | Coordinates |
+----------------------------------------+-------------+
| SetAnchorPoint                         | \[in\]      |
|                                        | Double      |
|                                        | WorldX,\    |
|                                        | \[in\]      |
|                                        | Double      |
|                                        | WorldY,\    |
|                                        | \[in\]      |
|                                        | Double      |
|                                        | WorldZ      |
+----------------------------------------+-------------+
| ShowAboutBox                           |             |
+----------------------------------------+-------------+
