# GMViewListeners

[GMViewListeners]{style="font-weight: bold;"} manages commands that are
listening to events in the MapViews.

[Typelib: ]{style="font-weight: bold;"}PCmdMgr  [ProgID:
]{style="font-weight: bold;"}n/a

+-------------------------------------+---------------------+----------+
| Properties:                         |                     |          |
+-------------------------------------+---------------------+----------+
| Count                               | Long                | r        |
+-------------------------------------+---------------------+----------+

 

+-------------------------+--------------------------------------------+
| Methods:                |                                            |
+-------------------------+--------------------------------------------+
| Add                     | \[in\] Object pViewWindow,\                |
|                         | \[in\] Object pCommand                     |
+-------------------------+--------------------------------------------+
| CanActivate             | \[in\] Long CommandType,\                  |
|                         | \[in\] Long ListenerMask\                  |
|                         | \[out,retval\] Boolean                     |
+-------------------------+--------------------------------------------+
| CanRemoveView           | \[in\] Object pViewWindow,\                |
|                         | \[out,retval\] Boolean                     |
+-------------------------+--------------------------------------------+
| GetActiveCommand        | \[in\] Object pView,\                      |
|                         | \[out,retval\] Long                        |
+-------------------------+--------------------------------------------+
| GetListener             | \[in\] Long ListenerNum,\                  |
|                         | \[out\] Object pViewWindow,\               |
|                         | \[out\] Object pCommand,\                  |
|                         | \[out\] Long pCommandType,\                |
|                         | \[out\] Long pListenerMask                 |
+-------------------------+--------------------------------------------+
| Initialize              | \[in\] Object pApplication,\               |
|                         | \[in\] Object pCommandManager              |
+-------------------------+--------------------------------------------+
| NewMapWindow            | \[in\] Object pViewWindow,                 |
+-------------------------+--------------------------------------------+
| NotifyEndModal          |                                            |
+-------------------------+--------------------------------------------+
| NotifyStartModal        |                                            |
+-------------------------+--------------------------------------------+
| Remove                  | \[in\] Object pViewWindow,\                |
|                         | \[in\] Object pCommand                     |
+-------------------------+--------------------------------------------+
| RemoveAll               | \[in\] Object pViewWindow,                 |
+-------------------------+--------------------------------------------+
