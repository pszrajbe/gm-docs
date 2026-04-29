# GMQueuedEditControl

The [GMQueuedEditControl]{style="font-weight: bold;"} object is a
viewing tool that lets you review a queue, query, feature class, or
category.

[Typelib:]{style="font-weight: bold;"} QueuedEdit   
[ProgID:]{style="font-weight: bold;"} GMQueuedEditControl

+-----------------------------------------------+---------------+------+
| Properties:                                   |               |      |
+-----------------------------------------------+---------------+------+
| ActiveItem                                    | Long          | r/w  |
+-----------------------------------------------+---------------+------+
| ActiveQueueName                               | String        | r/w  |
+-----------------------------------------------+---------------+------+
| AddItemToSelectSet                            | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| AdditionalCommandsButtonVisible               | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| Application                                   | GeoMedia      | r/w  |
|                                               | Application   |      |
|                                               | Object        |      |
+-----------------------------------------------+---------------+------+
| AutoAdvanceWhenStatusChanges                  | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| ClearQELegendWhenQueueCloses                  | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| CloseQueueButtonVisible                       | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| DataWindowButtonVisible                       | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| DescriptionBoxVisible                         | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| DisplayLocatorInAllOtherMapWindows            | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| DisplayLocatorInQEMapWindow                   | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| DisplayQEDataWindow                           | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| EnableLocatorBox                              | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| EnableLocatorCrossHairs                       | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| FitAndZoomOutPercent                          | Long          | r/w  |
+-----------------------------------------------+---------------+------+
| HonorOtherMapWindowProperties                 | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| hWnd                                          | Long          | r    |
+-----------------------------------------------+---------------+------+
| NavigationOptionsButtonVisible                | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| OptionsButtonVisible                          | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| OptionsGeneralTabVisible                      | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| OptionsLocatorTabVisible                      | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| OptionsViewTabVisible                         | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| QueueDataWindowTag                            | String        | r/w  |
+-----------------------------------------------+---------------+------+
| QueueMapWindowTag                             | String        | r/w  |
+-----------------------------------------------+---------------+------+
| QueueSelectionComboboxVisible                 | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| ShowNumberOfQueueItems                        | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| StatusComboboxVisible                         | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| ViewOptionsButtonsVisible                     | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| WindowViewOption                              | enum          | r/w  |
+-----------------------------------------------+---------------+------+
| ZoomFactor                                    | Long          | r/w  |
+-----------------------------------------------+---------------+------+

 

+----------------------------------------+---------------------+
| Methods:                               |                     |
+----------------------------------------+---------------------+
| DeleteQueue                            | \[in\] String Qname |
+----------------------------------------+---------------------+
| RestoreDefaults                        | \[in\] String       |
|                                        | callerID,\          |
|                                        | \[in\]              |
|                                        | PreferenceSet       |
|                                        | PreferenceSet       |
+----------------------------------------+---------------------+
| SetItemDscFieldName                    | \[in\] String       |
|                                        | Qname,\             |
|                                        | \[in\] String       |
|                                        | DscFieldName        |
+----------------------------------------+---------------------+
| SetItemGeometryFieldName               | \[in\] String       |
|                                        | Qname,\             |
|                                        | \[in\] String       |
|                                        | GeometryFieldName,\ |
|                                        | \[in, Optional\]    |
|                                        | Object Style,\      |
|                                        | \[in, Optional\]    |
|                                        | Boolean UseForMBR   |
+----------------------------------------+---------------------+
| SetItemStatusFieldName                 | \[in\] String       |
|                                        | Qname,\             |
|                                        | \[in\] String       |
|                                        | StatusFieldName     |
+----------------------------------------+---------------------+
| SetItemStatusList                      | \[in\] String       |
|                                        | Qname,\             |
|                                        | \[in\] String       |
|                                        | StatusName,\        |
|                                        | \[in\] Long Value   |
+----------------------------------------+---------------------+
| StoreDefaults                          | \[in\] String       |
|                                        | callerID,\          |
|                                        | \[in\]              |
|                                        | PreferenceSet       |
|                                        | PreferenceSet       |
+----------------------------------------+---------------------+

 

+----------------------+-----------------------+
| **Events**           |                       |
+----------------------+-----------------------+
| BeforeMove           | \[in\]                |
|                      | eQueueNavigationModes |
|                      | NavigationMode,\      |
|                      | \[in\] Long           |
|                      | CurrentItemNumber,\   |
|                      | \[in\] Variant        |
|                      | vCurrentBookmark,\    |
|                      | \[in\] GRecordset     |
|                      | Recordset,\           |
|                      | \[in\] String Qname   |
+----------------------+-----------------------+
| AfterMove            | \[in\]                |
|                      | eQueueNavigationModes |
|                      | NavigationMode,\      |
|                      | \[in\] Long           |
|                      | CurrentItemNumber,\   |
|                      | \[in\] Variant        |
|                      | vCurrentBookmark,\    |
|                      | \[in\] GRecordset     |
|                      | Recordset,\           |
|                      | \[in\] String Qname   |
+----------------------+-----------------------+
| SelectionChange      |                       |
+----------------------+-----------------------+
| StatusChange         | \[in\] Int            |
|                      | statusvalue,\         |
|                      | \[in\] Variant        |
|                      | vBookmark,\           |
|                      | \[in\] GRecordset     |
|                      | Recordset,\           |
|                      | \[in\] String Qname   |
+----------------------+-----------------------+

 

[Related Topics:]{style="font-weight: bold;"}

[GMQueueOutput](QueueOutput.htm)

 

 
