# DockableControl / DockableControls

[DockableControl ]{style="font-weight: bold;"}is a custom ActiveX
control that is available in GeoMedia which contains 1 or more controls
and can "float" or "dock" to the GeoMedia framework . This control
exposes its own set of custom properties, methods and events. This can
be used when developing modeless commands that require a form (e.g.
digitizing menu).

[Typelib:]{style="font-weight: bold;"} GeoMedia 
[ProgID:]{style="font-weight: bold;"} GeoMedia.DockableControl

+--------------------------------+------------------------+-----+
| Properties:                    |                        |     |
+--------------------------------+------------------------+-----+
| Application                    | IDispatch              | r   |
+--------------------------------+------------------------+-----+
| AutoStretch                    | Boolean                | r/w |
+--------------------------------+------------------------+-----+
| Caption                        | String                 | r/w |
+--------------------------------+------------------------+-----+
| ControlObject                  | IDispatch              | r   |
+--------------------------------+------------------------+-----+
| Height                         | Long                   | r/w |
+--------------------------------+------------------------+-----+
| Left                           | Long                   | r/w |
+--------------------------------+------------------------+-----+
| Parent                         | IDispatch              | r   |
+--------------------------------+------------------------+-----+
| Persistence                    | Long                   | r/w |
+--------------------------------+------------------------+-----+
| ProgID                         | String                 | r   |
+--------------------------------+------------------------+-----+
| Resizable                      | Boolean                | r/w |
+--------------------------------+------------------------+-----+
| Top                            | Long                   | r/w |
+--------------------------------+------------------------+-----+
| UserControl                    | Boolean                | r/w |
+--------------------------------+------------------------+-----+
| Visible                        | Boolean                | r/w |
+--------------------------------+------------------------+-----+
| Width                          | Long                   | r/w |
+--------------------------------+------------------------+-----+

[DockableControls]{style="font-weight: bold;"} is a collection of
DockableControl objects.

+----------------------------------+-------------------------+---+
| Properties:                      |                         |   |
+----------------------------------+-------------------------+---+
| Application                      | Object                  | r |
+----------------------------------+-------------------------+---+
| Count                            | Long                    | r |
+----------------------------------+-------------------------+---+
| Parent                           | Object                  | r |
+----------------------------------+-------------------------+---+

 

+--------------------+------------------+
| Methods:           |                  |
+--------------------+------------------+
| Append             | \[in\] Object    |
|                    | pDockableControl |
+--------------------+------------------+
| Item               | \[in\] Variant   |
|                    | vIndex           |
+--------------------+------------------+
| Remove             | \[in\] Variant   |
|                    | index            |
+--------------------+------------------+
