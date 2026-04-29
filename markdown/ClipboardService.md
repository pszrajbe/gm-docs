# ClipboardService

[ClipboardService]{style="font-weight: bold;"} provides the automation
interface to the Mapview Snapshot method and the Dataview Snapshot, Cut,
Copy and Paste methods.

[Typelib:]{style="font-weight: bold;"} PClient [ProgID:
]{style="font-weight: bold;"}GeoMedia.ClipboardService

  ---------------- ------------- -----
  Properties:                     
  IncludeHeaders   VARANT_BOOL   r/w
  ---------------- ------------- -----

 

+-----------------------------+----------------------------------------+
| Methods:                    |                                        |
+-----------------------------+----------------------------------------+
| Copy                        | \[in\] Variant pDataView               |
+-----------------------------+----------------------------------------+
| Cut                         | \[in\] Variant pDataView               |
+-----------------------------+----------------------------------------+
| Paste                       | \[in\] Variant pDataView               |
+-----------------------------+----------------------------------------+
| SnapShot                    | \[in\] Variant View                    |
+-----------------------------+----------------------------------------+
| SnapShotWithMarginalia      | \[in\] Variant MapView,\               |
|                             | \[in, optional\] Variant ScaleBar,\    |
|                             | \[in, optional\] Variant NorthArrow,\  |
|                             | \[in, optional\] Variant LegendView    |
+-----------------------------+----------------------------------------+

 

+-----------------------------------+-----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| RecordProcessed                   | \[in\] Long IProcessedRecords,\   |
|                                   | \[in\] String ErrorMessage,\      |
|                                   | \[out\] Boolean                   |
|                                   | vbCancelRemainingRecords          |
+-----------------------------------+-----------------------------------+

 
