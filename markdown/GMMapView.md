# GMMapView

[GMMapView ]{style="font-weight: bold;"}is an ActiveX control that is
the primary display control for GeoMedia map features. It provides a
view of feature geometries, images, labels, North arrow, scale bar, and
legend.

[Typelib:]{style="font-weight: bold;"} GMMapView     [ProgID:
]{style="font-weight: bold;"}GMMapView

+----------------------------------------------+---------------+-----+
| Properties:                                  |               |     |
+----------------------------------------------+---------------+-----+
| BackgroundColor                              | Long          | r   |
+----------------------------------------------+---------------+-----+
| ConsumedEvent                                | Boolean       | r   |
+----------------------------------------------+---------------+-----+
| CoordSystemsMgr                              | Object        | r   |
+----------------------------------------------+---------------+-----+
| CustomCursorFilename                         | String        | r/w |
+----------------------------------------------+---------------+-----+
| DefaultZ                                     | Double        | r/w |
+----------------------------------------------+---------------+-----+
| Dispatch                                     | Object        | r   |
+----------------------------------------------+---------------+-----+
| DisplayScale                                 | Double        | r   |
+----------------------------------------------+---------------+-----+
| DisplayUpdateInterval                        | Long          | r/w |
+----------------------------------------------+---------------+-----+
| HighlightColor                               | Long          | r   |
+----------------------------------------------+---------------+-----+
| HighlightedObjects                           | Object        | r   |
+----------------------------------------------+---------------+-----+
| Legend                                       | Object        | r/w |
+----------------------------------------------+---------------+-----+
| LocateTolerance                              | Double        | r/w |
+----------------------------------------------+---------------+-----+
| MapViewSelectedObjects                       | Object        | r   |
+----------------------------------------------+---------------+-----+
| MousePointer                                 | Long          | r/w |
+----------------------------------------------+---------------+-----+
| PreserveMapScaleWhenResizing                 | Boolean       | r/w |
+----------------------------------------------+---------------+-----+
| Roll                                         | Double        | r/w |
+----------------------------------------------+---------------+-----+
| Rotation                                     | Double        | r   |
+----------------------------------------------+---------------+-----+
| SelectBehavior                               | Long          | r/w |
+----------------------------------------------+---------------+-----+
| SelectBehaviorConditions                     | Long          | r/w |
+----------------------------------------------+---------------+-----+
| SelectBehaviorZoomFactor                     | Double        | r/w |
+----------------------------------------------+---------------+-----+
| SelectColor                                  | Long          | r   |
+----------------------------------------------+---------------+-----+
| Tilt                                         | Double        | r/w |
+----------------------------------------------+---------------+-----+
| ZoomFactor                                   | Double        | r   |
+----------------------------------------------+---------------+-----+

 

+--------------------------------+-------------------+
| Methods:                       |                   |
+--------------------------------+-------------------+
| AboutBox                       |                   |
+--------------------------------+-------------------+
| BeginDynamic                   |                   |
+--------------------------------+-------------------+
| BroadcastWorldPoint            | \[in\] Long       |
|                                | nMsg,\            |
|                                | \[in\] Long       |
|                                | nMetaFlag,\       |
|                                | \[in\] Double     |
|                                | Worldx,\          |
|                                | \[in\] Double     |
|                                | Worldy,\          |
|                                | \[in\] Double     |
|                                | Worldz,\          |
|                                | \[in, opt\]       |
|                                | Variant bCursor   |
+--------------------------------+-------------------+
| Center                         | \[in\] Double x,\ |
|                                | \[in\] Double y,\ |
|                                | \[in\] Double z   |
+--------------------------------+-------------------+
| CenterSelectedObjects          |                   |
+--------------------------------+-------------------+
| EndDynamic                     |                   |
+--------------------------------+-------------------+
| ExecutePrint                   | \[in\] Variant    |
|                                | preferenceSet,\   |
|                                | \[in\] Variant    |
|                                | scaleBar,\        |
|                                | \[in\] Variant    |
|                                | northArrow,\      |
|                                | \[in\] Variant    |
|                                | outFile,\         |
|                                | \[in\] Variant    |
|                                | interruptDialog   |
+--------------------------------+-------------------+
| Fit                            |                   |
+--------------------------------+-------------------+
| FitSelectedObjects             | \[in\] Double     |
|                                | dZoom             |
+--------------------------------+-------------------+
| GetRange                       | \[out\] Double    |
|                                | x1,\              |
|                                | \[out\] Double    |
|                                | y1,\              |
|                                | \[out\] Double    |
|                                | z1,\              |
|                                | \[out\] Double    |
|                                | x2,\              |
|                                | \[out\] Double    |
|                                | y2,\              |
|                                | \[out\] Double z2 |
+--------------------------------+-------------------+
| Pan                            | \[in\] Double     |
|                                | deltaX,\          |
|                                | \[in\] Double     |
|                                | deltaY,\          |
|                                | \[in\] Double     |
|                                | deltaZ            |
+--------------------------------+-------------------+
| PreviousView                   |                   |
+--------------------------------+-------------------+
| Refresh                        | \[in,             |
|                                | opt\]Variant      |
|                                | bRedrawAll        |
+--------------------------------+-------------------+
| Rotate                         | \[in\] Double     |
|                                | angle             |
+--------------------------------+-------------------+
| WindowToWorld                  | \[in\] Long       |
|                                | windowX,\         |
|                                | \[in\] Long       |
|                                | windowY,\         |
|                                | \[out\] Double    |
|                                | worldX,\          |
|                                | \[out\] Double    |
|                                | worldY,\          |
|                                | \[out\] Double    |
|                                | worldZ            |
+--------------------------------+-------------------+
| WorldToWindow                  | \[in\] Double     |
|                                | worldX,\          |
|                                | \[in\] Double     |
|                                | worldY,\          |
|                                | \[in\] Double     |
|                                | worldZ,\          |
|                                | \[out\] Long      |
|                                | windowX,\         |
|                                | \[out\] Long      |
|                                | windowY           |
+--------------------------------+-------------------+
| Zoom                           | \[in\] Boolean    |
|                                | bZoomOut,\        |
|                                | \[in\] Boolean    |
|                                | bZmOnCntrPt,\     |
|                                | \[out\] Double    |
|                                | zoomPtX,\         |
|                                | \[out\] Double    |
|                                | zoomPtY,\         |
|                                | \[out\] Double    |
|                                | zoomPtZ,\         |
|                                | \[in,             |
|                                | optional\]Variant |
|                                | bMv               |
+--------------------------------+-------------------+
| ZoomArea                       | \[in\] Double     |
|                                | x1,\              |
|                                | \[in\] Double     |
|                                | y1,\              |
|                                | \[in\] Double     |
|                                | z1,\              |
|                                | \[in\] Double     |
|                                | x2,\              |
|                                | \[in\] Double     |
|                                | y2,\              |
|                                | \[in\] Double z2  |
+--------------------------------+-------------------+

 

+-----------------------+-------------------------+
| Events:               |                         |
+-----------------------+-------------------------+
| AfterExtentChange     | \[in\]                  |
|                       | ExtentChangeConstants   |
|                       | extentConstants,        |
|                       |                         |
|                       | \[in\] Double x1,       |
|                       |                         |
|                       | \[in\] Double y1,       |
|                       |                         |
|                       | \[in\] Double z1,       |
|                       |                         |
|                       | \[in\] Double x2,       |
|                       |                         |
|                       | \[in\] Double y2,       |
|                       |                         |
|                       | \[in\] Double z2,       |
|                       |                         |
|                       | \[in\] Boolean canceled |
+-----------------------+-------------------------+
| AfterPropertyChange   | \[in\]                  |
|                       | PropertyChangeConstants |
|                       | propertyConstants,      |
|                       |                         |
|                       | \[in\] Variant          |
|                       | newValue,               |
|                       |                         |
|                       | \[in\] Boolean canceled |
+-----------------------+-------------------------+
| BeforeExtentChange    | \[in\]                  |
|                       | ExtentChangeConstants   |
|                       | extentConstants,        |
|                       |                         |
|                       | \[in\] Double x1,       |
|                       |                         |
|                       | \[in\] Double y1,       |
|                       |                         |
|                       | \[in\] Double z1,       |
|                       |                         |
|                       | \[in\] Double x2,       |
|                       |                         |
|                       | \[in\] Double y2,       |
|                       |                         |
|                       | \[in\] Double z2,       |
|                       |                         |
|                       | \[in/out\] Boolean      |
|                       | cancel                  |
+-----------------------+-------------------------+
| BeforePropertyChange  | \[in\]                  |
|                       | PropertyChangeConstants |
|                       | propertyConstants,      |
|                       |                         |
|                       | \[in\] Variant          |
|                       | oldValue,               |
|                       |                         |
|                       | \[in/out\] Variant      |
|                       | newValue,               |
|                       |                         |
|                       | \[in/out\] Boolean      |
|                       | cancel                  |
+-----------------------+-------------------------+

 
